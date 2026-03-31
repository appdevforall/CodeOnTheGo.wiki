Code on the Go has a global [experiments flag](https://www.appdevforall.org/flags/) that controls visibility of early-stage or in-development features. Plugins can also query this flag to conditionally enable experimental  functionality.

## IdeFeatureFlagService

Plugins access the experiments flag through `IdeFeatureFlagService`, available from the  `ServiceRegistry`.
```
interface IdeFeatureFlagService {
    fun isExperimentsEnabled(): Boolean
}
```

## isExperimentsEnabled(): Boolean

Returns `true `if the user has enabled experiments on their device (i.e., the `CodeOnTheGo.exp` file exists in their Downloads). Returns `false `otherwise.                                                   

## Usage

Retrieve the service during `initialize()` or `activate()` and use it to gate experimental features:
```
class MyPlugin : IPlugin {
    private lateinit var context: PluginContext

    override fun initialize(context: PluginContext): Boolean {
        this.context = context
        return true
    }

    override fun activate(): Boolean {                                                              
        val featureFlags = context.services.get(IdeFeatureFlagService::class.java)
                                                                                                    
        if (featureFlags?.isExperimentsEnabled() == true) {
            context.logger.info("Experiments enabled, activating beta features")
            enableBetaFeatures()                                                                    
        } else {
            context.logger.info("Experiments disabled, running stable features only")              
        }       
        return true
    }
}
```