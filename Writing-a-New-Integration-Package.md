Here are all the things that go into writing a new Integration Package:

## Development

- [ ] Include a `go.mod` file
- [ ] Supportability metric for tracking usage:
  * Add an `init` function similar to:
  ```go
   func init() { internal.TrackUsage("integration", "datastore", "redigo") }
  ```
- [ ] Godocs documentation:
  - [ ] Package level doc
  - [ ] Method/func level docs
  - [ ] Examples (either Godoc style or in the method/func doc)
- [ ] Full code example
- [ ] Update README integrations list
- [ ] Add CHANGELOG entry
- [ ] Create a simple README for the integration directory
- [ ] Add testing to travis

### Datastore Specific

- [ ] Gather the host/port for instance info metrics

## Upon Release

- [ ] Update docs site integrations list [here](https://docs.newrelic.com/docs/agents/go-agent/get-started/go-agent-compatibility-requirements#frameworks)
- [ ] Update Angler for the new Supportability metric created [here](https://source.datanerd.us/agents/angler/blob/master/src/main/resources/metric_names.txt)
- [ ] Add a tag for the new integration package, eg. `v3/integrations/nrredis-v7/v1.0.0`