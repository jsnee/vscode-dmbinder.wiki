The DMBinder extension has an extensive (and continually expanding) set of content generation tools.

There are currently 5 main types of content generators (there is *technically* another generator type, "import", but that simply imports the generator configuration from another file):
- [Basic](#content-generation-basic)
- [Markov](#content-generation-markov)
- [Multiline](#content-generation-multiline)
- [Roll Table](#content-generation-roll-table)
- [Switch](#content-generation-switch)

Configuration of your content generators are stored in JSON format in files that use the extension `.dmbgen.json`. These files (or a folder that contains these files) is added to your `campaign.json` file.

There are three main parts of a `.dmbgen.json` file: the generator type, the generator values, and an optional list of additional generators referenced by the main generator. Subsequent generators are invoked by wrapping the name of the generator you want to call in curly braces, **{}**. An

### Content Generation: Basic
The "basic" content generator is just that, basic. All it does is simply pick, at random, from a list of provided values.

#### Basic Content Generation Example
`coolNames.dmbgen.json`:
```json
{
    "generatorType": "basic",
    "values": [
        "John",
        "Kathy",
        "Sam"
    ]
}
```
Example Output:
```
Kathy
```

### Content Generation: Markov
The "Markov" content generator uses Markov chains to generate original names or words based on an existing sampleset. More information on how Markov chains work can be found on [Wikipedia](https://en.wikipedia.org/wiki/Markov_chain), but this Markov chain implementation is based on the one listed on (possibly one of my favorite websites to use for D&D, and one of my biggest inspiriations for this extension) [donjon.bin.sh](https://donjon.bin.sh/code/name/).

#### Markov Content Generation Example
`coolNames.dmbgen.json`:
```json
{
    "generatorType": "markov",
    "values": [
        "John",
        "Kathy",
        "Sam",
        "Fred",
        "George",
        "Elizabeth",
        "Angela",
        "Billy",
        "Meredith"
    ]
}
```
Example Output:
```
Joreoreo
```
**NOTE:** This example is almost identical to the one above, but will generate completely different content. Instead of picking one of the options in the "values" list, it uses those values to generate a Markov chain cache which it uses to generate a completely "new" value that tries to use patterns found in the list of values provided. When using Markov generation, the more values you can provide, the better it works.

### Content Generation: Multiline
The "multiline" content generator is primarily intended to be used in conjunction with other content generators (but I suppose *could* be used alone). It's sole purpose is to combine **all** of the values listed, instead of picking just one.

#### Multiline Content Generation Example
`magicSword.dmbgen.json`:
```json
{
    "generatorType": "multiline",
    "values": [
        "> ### Magic Sword",
        ">___",
        "> This is a really cool item!"
    ]
}
```
Output:
```markdown
> ### Magic Sword
>___
> This is a really cool item!
```

Again, this generator is more useful when you reference other generators, as covered [below](#referencing-other-generator-sources).

### Content Generation: Roll Table
The "roll table" content generator is similar to basic, but the values are weighted. Each value is assigned a value (or range of values), beginning at 1, in the configuration. When content is generated, a random number is picked, between 1 and the highest number specified in the configuration, and whichever value that corresponds with is chosen.

#### Roll Table Content Generation Example
`coolTreasures.dmbgen.json`:
```json
{
    "generatorType": "rollTable",
    "rollValues": {
        "1-2": "10gp",
        "3-4": "3 emeralds",
        "5-6": "+1 longsword",
        "7-8": "+1 Ring of Protection",
        "9": [
            "Scroll of Wish",
            "Bag of Holding",
            "+3 Leather Armor"
        ]
    }
}
```
In the example above, there would be a random roll on a d9 (random number chosen between 1 and 9)
Example Outcome (assuming a 4 was "rolled"):
```
3 emeralds
```

### Content Generation: Switch
The "switch" content generator has an attribute that controls the outcome (called "condition") and a list of possible values for that attribute, where each possible value has either a single result or a list of results to pick from randomly. If the condition already has a value in the current context, then the value is chosen from the corresponding value for that condition. But if the condition doesn't have a value in the current context, one is picked randomly from the list of values and assigned to that attribute in the current context.

Say you had a name generator. That name generator might have a switch generator to generate a name based on an attribute called "race". Your switch generator may have a list of possible "races" ("human", "dwarf", "elf", etc.) where each "race" had either a list of names to pick from, or a single result that called a subsequent generator (i.e. the "human" result calls another generator called "humanName"). When you call the generator, if you had specified a value for "race", it would pick the value (or randomly from the list of values, if you specify a list rather than a single value) for that race. If you don't specify a "race", it will pick a random value for "race", save that value for the "race" attribute in the current context (for other generators that may use it) and then picks a corresponding result from the race it picked.

#### Switch Content Generation Example
`coolNames.dmbgen.json`:
```json
{
    "generatorType": "switch",
    "condition": "race",
    "switchValues": {
        "dwarf": "Gimli",
        "elf": "Legolas",
        "human": "Aragorn"
    }
}
```
Outcome (assuming "dwarf" was specified for "race"):
```
Gimli
```

## Referencing Other Generator Sources
Coming soon!

## Importing Generators From Other Files
Coming soon!