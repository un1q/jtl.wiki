# Motivation

Sometimes you just need to transform JSON into another JSON (or string). This is the right tool: simple language for such transformations.

# Disclaimer

I made this project (including this manual) for future-me. If for some reason you are not future-me, feel free to do anything you like with this project as far, as you are not killing people with it. MIT Licence applied. But don't kill people.

# How to use it?

jlt works on json files, so you need jlt script and some json. You can use files paths or strings as parameter:

```
jlt -jsonPath somePath -jltPath somePath
```

```
jlt -jsonString "{...json...}" -jltString "$.this.is.some.jlt"
```

jlt is simple language made to be as compact as possible. It uses JsonPath, so if you are not familiar with it, check https://goessner.net/articles/JsonPath/

jlt is json-compatible. It means, every valid json is valid jlt. You can find json grammar here: https://www.json.org/json-en.html.

jlt is made in .NET framework 4.7.2. I have no motivation to convert it into .NET Core.

jlt adds some own syntax, described in examples below.

# Each JSON is JLT

jlt is json-compatible. It means, you can simply use json as jtl. So this is valid jlt:

```
{ 
  "this" : ["is", "JLT"]
}
```

It's not useful one, because it will always return the same json, but it's valid.
This JLT feature is important, because it makes it easy to create json from other json.
Obviously string is also an valid Json, so don't worry if you want single string as an output.

# JsonPath

## Introduction

You can use JsonPath inside jlt, to evaluate some elements, based on original json. If you are not familiar with JsonPath, check https://goessner.net/articles/JsonPath/. In short, JsonPath is like XPath, but for json.

Let's say, you have json with list of people and you want to group them based on node "sex". This is jtl that does that:

```
{ 
  "females" : $.people[?(@.sex = "female")],
  "males" : $.people[?(@.sex = "male")]
}
```

In this example, $.people[?(@.sex = "female")] will be replaced with array of elements from original json.

Of course you can go further. Now let's say people array in original json contains a lot of information, but you are interested only in names:

```
{ 
  "females" : $.people[?(@.sex = "female")].name,
  "males" : $.people[?(@.sex = "male")].name
}
```

an output json will contain two arrays of names.

## Conditions

You can use logical operators "and" and "or" in JTL. For example:

```
$.people[?(@.age > 20 and @.age < 30)]
```

Unfortunately brackets inside conditions are not implemented yet. 

## Square brackets style

You can use different JsonPath syntax, you you prefer brackets instead of dots:

```
$['people']['name']
```

## Index operator

Taking n'th index from an array:

```
$.people[0].name
```

## Not implemented JsonPath features
Some JsonPath elements are not implemented yet: `..`, `*`, array slicing.

# String concatenation

For sake of simplicity, elements separated with space are translated into strings and joined with space separator, for example:

```
"His" "name is" $.name $.surname
```

will return one string.

# Arrays concatenation

You can concatenate arrays of string with ```+```:

``` 
$.path.node+.somearray
```

Since concatenation is made with no separator, you can find this example more useful:

``` 
$+.path.node(@.somearray "\r\n")
```

# Arrays concatenation with separator

Since version 3.0 one can define separator when concatenating
``` 
$+"\r\n".path.node
```

# For each loop and tags

You can use brackets inside paths. It makes "for each" syntax. If json node is an array, it will return an array. If not, it will return single element.
Example:

```
$.people("name: " @.name @.surname)
```

You can use `#` to tag current json tree element and use it inside of those brackets, like this:

```
$.people#pp("name: " #pp.name #pp.surname)
```

This may me handy if you have JsonPath inside JsonPaths.

# Examples

Getting all trello lists with cards inside of those lists:

```
{
	"name" : $.name ,
	"lists" : $.lists#LIST(
		{
			"name"  : #LIST.name,
			"cards" : $.cards[?(@.idList = #LIST.id)]#CARD(
				{
					"name" : #CARD.name,
					"url"  : #CARD.shortUrl
				}
			)
		}
	)
}
```

Let's explain this example. We want to get some information from one json and create other json based on those. As you may see, result will contain one element with `name` and `lists`.

`$.name` is JsonPath reffering to original json. If will be replaced with JsonPath evaluation.

`$.lists#LIST(` is loop over all lists nodes in original json. `#LIST` is tag (an alias) of element in each loop.

We want `lists` to contains `cards` node with array of all cards in each list. Unfortnately, original json have different structure: `$.lists` contains lists with `id` node. `$.cards` is an array of all cards in all lists. Each `$.cards` element contains `listId` node.

To fill `cards` array, we need to find all `card` nodes, with `idList` value pointing to our list. Luckly, we can use `LIST` tag, we created earier: `$.cards[?(@.idList = #LIST.id)]` means "find all cards in root, that cards.idList equals #LIST.id.

For each carch we want to create element with two nodes: `name` and `url`. Be aware of `{}` inside loop brackets: `"cards" : $.cards[?(@.idList = #LIST.id)]#CARD( { ... } )`

# jlt.exe arguments

There are two ways of define json and jlt: path to file (this is recommended) or as a string. Unfortunately special characters escaping while using the second option is complicated, so be aware, if you are stubborn to use it.

use this:

`  jlt --jsonPath somePath --jltPath somePath`

possible, but use with caution:

`  jlt --jsonPath somePath --jltPath "{jlt}"`

`  jlt --jsonString "{json}" --jltString "{jlt}"`

`  jlt --jsonString "{json}" --jltPath somePath`


Using -jsonPath and -jltPath is straightforward. Remember to escape characters when using -jsonString and -jltString. For example: 

```
jlt.exe --jsonPath C:\temp\trello.json --jltString ('$.lists[1]#LIST($.cards[?(@.idList = #LIST.id)].name)' -replace '"','\"')
```

If you are struggle how your real jlt or json looks like, when using --jltString or --jsonString, use --verbose (or -v) option to print them.

## --Pretty

Use --pretty (or -p) option for pretty print output json.

## --AsString

When your jlt returns single string it is saved as json, with all escaping.
It can be handy, but usually you want just print this string. You can use --AsString (or -s) option:

```
jlt.exe --jsonPath C:\path\to\trello.json --jltString ('$+.lists[1]#LIST($+"\r\n".cards[?(@.idList = #LIST.id)].name)' -replace '"','\"') -s
```

Disclaimer: this option is in experimental state at the moment. Remember to make jlt that returns string only. You can achieve that with arrays concatenations (```+``` character before dot, for example ```$+.path.node```). Check example above as well.

Obviously --pretty and --asString are not valid at the same time.

# TODO

There should be an options to use many jsons as input (one default and other as tags). I should be very easy to implement.

Also some JsonPath elements are missing:`..`,`*`, array slicing.

Brackets in conditions is also "must have" feature. Conditions interpreter should be improved in general.

# FAQ

lol