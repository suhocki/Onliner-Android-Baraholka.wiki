# Mapper
Implementation is [here][1]

## Limitations
1. Converters holder should contain converters with unique FROM -> TO type pairs, meaning if there are two converters doing the same thing, e.g. creating objects of type A to type B, mapper will select the first converter that will be able to do that.  

[1]: https://github.com/suhocki/starlord/blob/develop/app/src/main/kotlin/kt/school/starlord/domain/data/mapper/Converter.kt