# Using the Move Asteroids Mod

After [installing](https://github.com/Laserzwei/mos/wiki/Install-Instructions) every **newly** claimed asteroid will have the option `move Asteroid`. It is only accessable, when you are closer than 15km. When you enter that Menu you will be greeted with the following:

![](https://i.imgur.com/AqfjDZI.png)

The image was taken from within an alliance ship. The big `Transfer Ownership to you` button will make you the new owner of that asteroid. To do so you need the following permissions: `ManageStations, FoundStations, ModifyCrafts, SpendResources`.  When you own the asteroid you can click the same button, then named `Transfer to Alliance`, and it will belong to your alliance.

The `Select Sector` button will take you to the Galaxymap. There you select the destination sector with Left-Click. It will be **Highlighted white**. You may **_not_** chose the origin sector or (0:0).

Lastly click `Pay & Move`. This will cost you 500,000Cr (default) and transfer the asteroid on an instant into your previously selected Sector. It won't be in the Sector center, but somewhere in the outer area. Moving asteroids is a difficult task for your hyperdrive and you are lucky they even reach their destination sector...


## config
config.MONEY_PER_JUMP = 500000          

The cost in Credits for every asteroid-movement.

config.CALLDISTANCE = 1500

Distance from which you can start opening the menu. Divide by 100 to get the amount in km.

config.MAXDISPERSION = 4000

Distance on every Axis, +/-, in which the asteroid may appear in the target sector. Again: Divide by 100 to get the amount in km.

config.MAXTRANSFERRANGE = 1000

Maximum allowed transfer range. Uses Euclidian distance between current and target sector.