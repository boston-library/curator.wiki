# Adapters

## Description

The `adapter` classes are containers for wrapping and delegating to an instance `schema` object. These are stored in a `registry` and instances of these are stored in the `AbstractSerializer` when it is declared (See DSL Section for details).   Once the schema has serialized the record(s) these classes are used to parse the serialized results from a schema.(See Schema Section for more details.) This is implemented in the `serializable_hash` method. Once this is implemented and the `'key' => 'value' pairs are ordered properly the next phase is the render method. This wraps whatever encoder/renderer(specific to the format of the adapter) around the `serializable_hash` method. 

The respected JSON and XML `adapters` use the gems `oj` and `ox` by default for rendering. The `JSONAdapter` calls `Oj.dump(serializable_hash(..))` and the `XMLAdapter` calls `Ox.dump(serializable_hash(..))` in their respected `render` methods. The reason these two gems were selected was for their speed. If making a custom adapter that renders JSON or XML but the hash is formatted differently(eg. `JSONAPI`, `MARCXML`) you should inherit from these classes rather than `AdapterBase`


### Custom Adapters

As mentioned Curator has 3 built in adapters(`:null`,`:json`,and`xml` that all inherit from `Curator::Serializers::AdapterBase`. The Class also extends the `Forwardable` module and delegates the block building methods to the `schema`. If making a Custom adapter you will need to implement the following methods.

```
    def serializable_hash(record, serializer_params = {})
        #Pseudo code
         serialized_result = schema.serialize(record, serializer_params.dup.reverse_merge!(adapter_key: :registered_adapter_key)
         
         return serialized_result if serializer_params.dup.fetch(:for_relation, false) #IMPORTANT IF Relations exist in schema!
         ##Post serialize serialized_result key => val formatting here####
 
         return serialized_result if root.blank?

         Concurrent::Hash[run_root_key_transform(record), serialized_result.deep_dup]
    end
 
    def render(record, serializer_params = {}
       MyEncoderOrRenderer.dump(serializable_hash(record,serializer_params)
    end
```

In `serializable_hash` it is important to note a few important details

1. `record` can be a collection or a single record the schema automatically resolves how to serialize those cases
2.  The `adapter_key` is the key that you have registered the custom adapter class as (see Registration)

3. the `for_relation` option relates to how the `relation` `facets` are serialized in the schema(See schema section for more details).

4. For formatting a hash see [format methods ](https://github.com/boston-library/curator/blob/1954d291cdd2c8aa0af04fb47983ceedd13ac339/lib/curator/serializers/adapters/json_adapter.rb#L28-L63) in the `JSONAdapter`

### Registering

You must register custom adapter classes you have made once implemented. This is easily accomplished in an `initializer`. 

```
ex. lib/custom_adapter.rb

class MyCustomAdapterClass < Curator::Serializers::AdapterBase
...
end

#ex config/initializers/curator.rb

Curator::Serializers.register_adapter(key: :my_custom_adapter, adapter: MyCustomAdapterClass)

#Note do not pass in adapter as a string.

```
     
         