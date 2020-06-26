# Motivation

Sometimes you just need to transform JSON into another JSON (or string). This is the right tool: simple language for such transformations.

# Disclaimer

I made this project (including this manual) for future-me. If for some reason you are not future-me, feel free to do anything you like with this project as far, as you are not killing people with it. MIT Licence applied. But don't kill people.

# How to use it?

jlt works on json files, so you need jlt script and some json. You can use files paths or strings as parameter:

` jlt -jsonPath somePath -jltPath somePath`

` jlt -jsonString "{...json...}" -jltString "$.this.is.some.jlt"`

jlt is simple language made to be as compact as possible. It uses JsonPath, so if you are not familiar with it, check https://goessner.net/articles/JsonPath/

jlt is json-compatible. It means, every valid json is valid jlt. You can find json grammar here: https://www.json.org/json-en.html.

jlt is made in .NET framework 4.7.2. I have no motivation to convert it into .NET Core.

# Examples

jlt is json-compatible. It means, you can simply use json as jtl. You can use JsonPath inside it, to evaluate some elements, based on original json.


Let's say, you want to group elements people based on node "sex":

` { 
  "females" : $.people[?(@.sex = "female")],
  "males" : $.people[?(@.sex = "male")]
} `

Now let's say you are interested only in subelement "names":

` { 
  "females" : $.people[?(@.sex = "female")].name,
  "males" : $.people[?(@.sex = "male")].name
} `

the result json will contain two arrays of names.

Another example of conditions inside jlt:

`$.people[?(@.age > 20 and @.age < 30)]`


You can also use different JsonPath syntax:

` $['people']['name'] `

` $.people[0].name `

...but some JsonPath elements are not implemented yet, because I didn't need them and I'm lazy: `..`, `*`, array slicing.


elements separated with space are translated into strings and joined with space separator, for example:

`"His" "name is" $.name $.surname`

will return one string.


You can use brackets inside paths, to concatenate elements inside, for example:

`$.people("name: " @.name @.surname)`

You can use `#` to tag current json tree element and use it inside of those brackets, like this:

`$.people#pp("name: " #pp.name #pp.surname)`

This may me handy if you have JsonPath inside JsonPaths.

# TODO

There should be an options to use many jsons as input (one default and other as tags). I should be very easy to implement.

Also some JsonPath elements are missing: `..`, `*`, array slicing

# FAQ

lol