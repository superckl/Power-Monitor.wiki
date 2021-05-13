Welcome to the Power-Monitor wiki! Here you will find some basic information on how to use the UPM mod. If you are a mod or modpack developer, see the [page for developers](https://github.com/superckl/Power-Monitor/wiki/Info-for-Developers).

UPM adds one block, the Universal Power Monitor. It allows you to monitor the energy storage and net gain of any connected blocks that can store and/or transfer energy. In creative mode, you can find it in the redstone tab, or in survival, craft it! The default recipe is
![](https://i.imgur.com/WSsBpZs.png)

When you first place and interact with the block, you will be told there is no stored network:
![](https://i.imgur.com/OnSLncH.png)

Let's build a simple network with Mechanism to try this out. We'll add an energy cell, a few machines, and a windmill. Note that the UPM must be connected to the network with cables! 
![](https://i.imgur.com/uqhE4Wc.png)

Now, clicking "Scan Network" will scan for any attached blocks and bring us to the network screen. Here we can monitor the status of our network with the energy storage broken into four types: Storage, Cable, Machine, and Generator. There is also a fifth type, Unknown, that you may encounter for less common mods and is only considered in the total energy storage. In this image, I am hovering my mouse over the "Total" bar, which shows a tooltip with information about the energy storage, the total storage, and the net energy gain per tick. There are also green "+" symbols indicating that block type is gaining energy. A red "-" will indicate it is losing energy.
![](https://i.imgur.com/4mkJxXf.png)

The inventory slots on the bottom of the GUI show the blocks discovered in the network and indicates how many total blocks were found (8 in this case). You can see that the UPM has found all of the Mekanism blocks we placed down and should also work with most common tech mods. Hovering over one of the blocks will show you it's name, type, and indicate that you can click to change the type.
![](https://i.imgur.com/eAjK17L.png)

By default, UPM uses the Tag system in Minecraft to identify the type of a block, but this might not match what you want it to be considered or there might not be a tag and the block will be the "UNKNOWN" type. In either of these cases, you can click the block to change it's type to what you want. Here, I have changed to windmill to a storage block for example. You will see that UPM is indicating you have changed the configuration and must rescan the network to save the changes. Rescanning is required because a block's type is important when determining what blocks are attached to the network (e.g., machines generally don't output energy). Simply click the "Rescan" button to initiate a network scan and save your changes.
![](https://i.imgur.com/IWEPnwU.png)

UPM attempts to monitor block updates and modify the network appropriately, but it impossible to account for everything. If you notice your network doesn't seem quite correct, you can simply press "Rescan" to initiate a scan of the attached network. If the discovered network is still not correct, you've likely encountered a compatibility issue that should be reported.

The second tab in the GUI is for redstone control. Currently, UPM supports reactor-control-like redstone output, meaning you specify an upper and lower threshold for energy storage. Below the lower threshold, the redstone output will be on. The redstone output will turn off when the storage reaches the upper threshold. You can also select which block types you would like to be considered in the redstone control.
![](https://i.imgur.com/DjaoCYC.png)

Selecting "STORAGE" as a considered type and saving my changes, you can see that the redstone is now on because the energy in type "STORAGE" is less than the lower threshold.
![](https://i.imgur.com/RjqE91b.png)

And that's it! Naturally, it is impossible to account for every tech mod that exists, so please report any issues you discover such inaccurate storage amounts or incomplete networks.