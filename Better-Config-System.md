<html>
<body>
</code></p><hr><h1>Better Config System</h1><p><strong>BetterLib</strong> provides an easy-to-use and dynamic configuration system for Minecraft mods built with <strong>Forge</strong>, <strong>NeoForge</strong>, and <strong>Fabric</strong>.<br>It allows developers to define config fields using annotations, automatically generate GUI screens, and handle file saving/loading — all with minimal boilerplate code.</p><hr><h2>📘 Features</h2><ul><li><p>🧱 <strong>Annotation-based config definition</strong><br>Use <code inline="">@Config</code> and <code inline="">@ConfigEntry</code> to mark config classes and fields.</p></li><li><p>⚙️ <strong>Automatic file saving/loading</strong><br>Config data is automatically serialized to and from JSON.</p></li><li><p>🪟 <strong>In-game GUI editor</strong><br>A fully customizable GUI screen lets players easily modify config values.</p></li><li><p>🔄 <strong>Live updates</strong><br>Changes are saved instantly and can trigger callbacks if needed.</p></li><li><p>🔁 <strong>Multi-loader support</strong><br>Works on <strong>Forge</strong>, <strong>NeoForge</strong>, and <strong>Fabric</strong> with the same config classes.</p></li></ul><hr><h2>📦 Setup Example (Common)</h2><h3>1. Create a Config Class</h3><pre><code class="language-java">package com.reggarf.mods.better_lib.example;

import com.reggarf.mods.better_lib.config.annotation.Config;
import com.reggarf.mods.better_lib.config.annotation.ConfigEntry;

@Config(fileName = "Demo_config")
public class DemoConfig {

    @ConfigEntry(category = "general", name = "Enable Feature")
    public boolean enableFeature = true;

    @ConfigEntry(category = "visual", name = "Render Distance")
    public int renderDistance = 12;

    @ConfigEntry(category = "performance", name = "Max FPS")
    public int maxFps = 120;
}
</code></pre><p>Each field will automatically appear in the config GUI with proper labels and categories.</p><hr><h2>⚙️ Forge / NeoForge Setup</h2><h3>Register the Config</h3><pre><code class="language-java">@Mod(Demo.MODID)
public class Demo {

    public static final String MODID = "demo";
    public static DemoConfig CONFIG;

    public Demo(IEventBus modEventBus, ModContainer modContainer) {
        CONFIG = BetterConfigManager.register(DemoConfig.class);
    }

    @Mod.EventBusSubscriber(
        modid = MODID,
        bus = Mod.EventBusSubscriber.Bus.MOD,
        value = Dist.CLIENT
    )
    public static class ClientModEvents {

        @SubscribeEvent
        public static void onClientSetup(FMLClientSetupEvent event) {
            event.enqueueWork(() -&gt; {
                ConfigScreenHandler.register(
                    MODID,
                    parent -&gt; BetterConfigScreenFactory.from(
                        DemoConfig.class,
                        CONFIG,
                        parent
                    )
                );
            });
        }
    }
}
</code></pre><h3>What this does</h3><ul><li><p>Loads <code inline="">Demo_config.json</code></p></li><li><p>Saves changes automatically</p></li><li><p>Registers a GUI config screen</p></li><li><p>Adds a <strong>Config</strong> button in the Mods menu</p></li></ul><hr><h2>🧵 Fabric Setup (Fabric + Mod Menu)</h2><p>On <strong>Fabric</strong>, config screens are integrated via <strong>Mod Menu</strong>.<br>No <code inline="">ClientModInitializer</code> or manual registration is required.</p><hr><h3>📦 Requirements</h3><pre><code class="language-gradle">modImplementation "com.terraformersmc:modmenu:${modmenu_version}"
</code></pre><hr><h3>1. Register the Config (Common Init)</h3><pre><code class="language-java">public class DemoFabric implements ModInitializer {

    public static DemoConfig CONFIG;

    @Override
    public void onInitialize() {
        CONFIG = BetterConfigManager.register(DemoConfig.class);
    }
}
</code></pre><hr><h3>2. Mod Menu Integration (Fabric-only)</h3><pre><code class="language-java">package com.reggarf.mods.demo.fabric;

import com.reggarf.mods.demo.DemoFabric;
import com.reggarf.mods.better_lib.config.DemoConfig;
import com.reggarf.mods.better_lib.config.gui.BetterConfigScreenFactory;
import com.terraformersmc.modmenu.api.ConfigScreenFactory;
import com.terraformersmc.modmenu.api.ModMenuApi;
import net.fabricmc.api.EnvType;
import net.fabricmc.api.Environment;

@Environment(EnvType.CLIENT)
public class DemoMenuIntegration implements ModMenuApi {

    @Override
    public ConfigScreenFactory&lt;?&gt; getModConfigScreenFactory() {
        return parent -&gt;
                BetterConfigScreenFactory.from(
                        DemoConfig.class,
                        DemoFabric.CONFIG,
                        parent
                );
    }
}
</code></pre><hr><h3>3. fabric.mod.json</h3><pre><code class="language-json">{
  "entrypoints": {
    "main": [
      "com.reggarf.mods.demo.DemoFabric"
    ],
    "modmenu": [
      "com.reggarf.mods.demo.fabric.DemoMenuIntegration"
    ]
  },
  "depends": {
    "modmenu": "*"
  }
}
</code></pre><p>✅ The <strong>Config</strong> button appears automatically in Mod Menu<br>✅ Runs client-only<br>✅ Safe on dedicated servers</p><hr><h2>🪟 Opening the Config Screen Manually</h2><p>You can open the config GUI anywhere in your code:</p><pre><code class="language-java">Minecraft.getInstance().setScreen(
    BetterConfigScreenFactory.from(
        DemoConfig.class,
        DemoFabric.CONFIG,
        Minecraft.getInstance().screen
    )
);
</code></pre><hr><h2>📁 Config File Location</h2><pre><code>.minecraft/config/Demo_config.json
</code></pre><p>Example generated file:</p><pre><code class="language-json">{
  "enableFeature": true,
  "renderDistance": 12,
  "maxFps": 120
}
</code></pre><hr><h2>🧠 Tips</h2><ul><li><p>Use <code inline="">category</code> to group options</p></li><li><p>Nested config classes are supported</p></li><li><p>Supports booleans, numbers, strings, enums, and lists</p></li><li><p>Same config classes work across all loaders</p></li></ul><hr><h2>🔁 Loader Comparison</h2>
Feature | Forge / NeoForge | Fabric
-- | -- | --
Config registration | Event-based | Common init
Config GUI | Extension point | Mod Menu
Client setup | Required | ❌ Not required
Server safe | ✅ | ✅

<hr><h2>🧩 Planned Features</h2><ul><li><p>Reset-to-default buttons</p></li><li><p>Tooltips per entry</p></li><li><p>Server/client config sync</p></li><li><p>Config versioning &amp; migration</p></li></ul><hr><h3>📌 Notes</h3><p>If Mod Menu is not installed on Fabric, the config GUI will simply not appear — configs will still load and save correctly.</p>
</body>
</html>