At the moment, the plugin manifest only contains a `type` field, which can be either `"external"` or `"installable"`. This field is used to determine how the plugin should be built and used in the Conductor framework as mentioned in [[Categories of Plugins]].

Example:

```json
{
  "type": "external"
}
```

## External Plugin Directory
On building plugins with `yarn build`, an aggregation of all the manifests is created for each plugin type. For example, `runner.json` contains a JSON object where the key is the name and the value is the manifest. This holds similarly for `common.json` and `web.json`
Example:

```json
{
    "cse": {
        "type": "installable"
    }
}
```
