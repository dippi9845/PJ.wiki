This is the page dedicated to how create a configuration file by hand

## How to specify the injection type
First you have to specify the injection type as field test `"Injection Type"`

```json
{
    "Injection Type" : "1"
}
```

* "1" is url injection type
* "2" is webdriver injection type (not supported yet)

## Url configuration file

### How to give name to configuration
This field is optional, but if you want to set it, just add this:

```json
{
    "name" : "Configuration name"
}
```
### Provide payloads inside the configuration file
This is a way to speficy the payloads to inject. if you want to put payloads inside the configuration file all you have to do is simple

```json
{
    "Payloads" : [
        "Payload 1",
        "Payload 2",
        "Payload 3",
        "Payload 4",
        "Payload 5"
    ]
}
```

### Link payload file 
This is another way to specify the payloads to use. If you don't wat to put hte payloads inside the configuration file you can link files by giving a path for each one, and you can specify the separetor for each pyloads, default is newline, but if you have a file of payloads with a different separetor for each peyload you can specify it.

```json
{
    "Payload Files" : [
        "pl/Payload1.txt",
        "path/Payload2.txt",
        "../../Payload3.txt",
    ],
    "Payload File Separetor" : "\n"
}
```

so the injector thinks that every file is like this
```
payload1skjhbshkfvsh
payload2sdjbfhsqd
klfdshgjbfhds
```
where every line is a pyload to inject

