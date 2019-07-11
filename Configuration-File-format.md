The format for the JSON configuration file is summarized in this page.

## JSON

The top level of the JSON file should contain the name of the module. This should be followed by options and value pairs which should always (**I THINK**) be a string.

```
{
  "Extension1":
  {
    "option1": "value1",
    "option2": "value2"
  },
  "Extension2":
  {
    "option1": "value"
  }
}
```

The format for the YML files is provided in the [docs](https://python-markdown.github.io/cli/)