[Vessel Programming Language Specification](https://github.com/Queatz/vessel)

## Cat eats Dog Example

```bash
Animal: {
  name: @it
  tummy: []

  eats: {
    @it tummy.push
  }
}

cat: 'Kitty Cat' Animal
dog: 'Gruffy'    Animal

dog cat.eats
```

## Classes and Functions Examples

```bash
Material: {

}

Material: {
  getName: {
    name
  }
}

Material: {
  getName: {
    name
  }
  setName: {
    name: @it
  }
}

Tree: Material {

}

Pine: Material Tree {

}
```

## Arrays Examples

```bash
x: [] {8: 22}

x 8 @System.print

# 22
```

## Objects Examples

```bash
Cat: {
  name @String.isInstanceOf || 'name' @TypeError ^
  born @Date.isInstanceOf   || 'born' @TypeError ^

  meow get: {
    `Meow! I, ${name}, was born on ${born}.` @System.print
  }
}

{} Cat

# TypeError: name

kitty: {name: 'Kitty', born: '2015-01-01' @Date} Cat

kitty.meow

# Meow! I, Kitty was born on Thu Jan 01 2015 00:00:00 GMT-0500 (EST).
```

## Imports Examples

```bash
Service: '../service' @system.import
```

### Scope Injection Examples

```bash
App: {
  run: {
    @Service
  }
}

{@Service get: {'wow' @System.print}} ({} App).run

# wow
```

### Logic Examples

```bash
success && ( ... ) || ( ... )
```

### Looping Examples

```bash
[1, 2, 3].each {

}

{
  alive @System.print
}.while {
  alive
}

{
  alive @System.print
}.until {
  !alive
}
```

## Try / Catch Examples

```bash
'error' ^
```

```bash
= {
  `event raised: ${@it}` @System.print
}

= @TypeError {
  'got a type error'
}

'wow' ^
'wow' @TypeError ^

# event raised: wow
# event raised: TypeError: wow
# got a type error
```