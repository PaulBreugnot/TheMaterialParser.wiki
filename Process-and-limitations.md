*TheMaterialParser* allows you to *semi*-automatize the extraction and standardization process of material compositions. But this is currently more a proof of concept. The tool should still need to be enhanced a lot, along with the quite raw process.

# Extraction process

As discribed in [the manual](https://github.com/PaulBreugnot/TheMaterialParser/wiki/Manual), *TheMaterialParser* allows you to perform multiple selections on several datasheets to try to extract compositions.

More precisely, for each datasheet : 
1. The [Tabula BasicExtractionAlgorithm](https://github.com/tabulapdf/tabula-java/blob/master/src/main/java/technology/tabula/extractors/BasicExtractionAlgorithm.java) is applied **with all the selections**.
2. For each parsed .csv, our algorithm try to parse `components` for each entry (vertical or horizontal, depending on the specified orientation).
3. A `composition` is considered as found if **all** the potential components are valid. If multiple selections produce valid compositions, the one with the most valid components is kept.

The code corresponding to this process can be found in the `processSelection` function of [datasheet_process_controller.rb](https://github.com/PaulBreugnot/TheMaterialParser/blob/master/app/controllers/datasheet_process_controller.rb).
## Component validation

For each selection, once a .csv has been extracted by Tabula, we do the following : 

### 1. Parse name
Try to parse the component name. To do so, we find all *words* in the potential name string using the `/\w+/` regular expression.

For each matching *word*, we look if it can be a periodic element full name **OR** a symbol looking on the [periodic elements table](https://github.com/PaulBreugnot/TheMaterialParser/blob/master/app/models/materials/periodic_table.csv). For now, only English names are supported.

This also represent a first name standardization of the parsed data. Each [component](https://github.com/PaulBreugnot/TheMaterialParser/blob/master/app/models/materials/component.rb) is actually represented as a Ruby object, with a full name and symbol field.

**Examples :**
* `"Manganese....................................."` => `Mn`
* `"Silicon (Si)"` => `Si`

### 2. Parse value
1. If the name is valid, check if a *value* field is present, because sometimes only the name column / line can be extracted, but without the value fields. From there, the component is considered as valid.

2. The component is considered as *balance* if `/(Bal)|(bal)|(Base)|(base)|>|≥/` matches.
3. The component is considered as *residual* if `/≤|</` matches.
4. The value.s is / are extracted scanning the string with `/\d+.\d+/`.
5. If two values match, the component is considered as a *range*. *value* becomes the mean of the two values, and matching values are saved as *minValue* and *maxValue*.

**Examples :**

1. Simple
* *Original .csv fields* : `Carbon (C),0.03`

* *Parsed component* : 
```ruby
Name : C
Value : 0.03
Range : false
MinValue : 
MaxValue : 
Balance : false
Residual : false
```

2. With range

* *Original .csv fields* : `Chromium (Cr),17.50 - 19.50`

* *Parsed component* :
```ruby
Name : Cr
Value : 18.5
Range : true
MinValue : 17.5
MaxValue : 19.5
Balance : false
Residual : false
```

3. Residual

* *Original .csv fields* : `Iron (Fe),Balance`

* *Parsed component* : 
```ruby
Name : Fe
Value : 
Range : 
MinValue : 
MaxValue : 
Balance : true
Residual : false
```

4. With unknown characters

* *Original .csv fields* : `Sulphur (S),0.015b)`

* *Parsed component* : 
```ruby
Name : S
Value : 0.015
Range : false
MinValue : 
MaxValue : 
Balance : false
Residual : false
```

5. Residual with value
* *Original .csv fields* : `C, ≤ 0.030`

* *Parsed component* : 
```ruby
Name : C
Value : 0.03
Range : false
MinValue : 
MaxValue : 
Balance : false
Residual : true
```


Find more details about composition parsing in [composition.rb](https://github.com/PaulBreugnot/TheMaterialParser/blob/master/app/models/materials/composition.rb)

# Known limitations
## Balance and residual
Other characters and words can probably be found to specify a component in balanced or a residual, that are not handled there.
However, this can simply be fixed adding them to the corresponding regular expressions.

## Valid but incomplete
When selections are applied to others datasheets, they can be detected as valid, but components can actually be missing.

**Example :**

![IncompleteSelectionExample](https://github.com/PaulBreugnot/TheMaterialParser/blob/master/docs/incomplete_example.png)

For now, the only solution to this problem is to manually check selections / extracted data from those datasheets, even if they are check as *parsed*.

## Complex tables
Currently, more complex tables are not handled.

**Example :**

![ComplexTable](https://github.com/PaulBreugnot/TheMaterialParser/blob/master/docs/complex_table_example.png)