Welcome to the Kombat wiki!

Step by step guide on how to use this framework, for Visual Studio:

1. Download Kombat.dll and add it to your mods folder, just like any other mod.
2. Add a reference to the dll.

<p align="center">
  <img src="https://github.com/Kurtchekov/Kombat/blob/master/wiki/addRef.png">
</p>
<p align="center">
  <img src="https://github.com/Kurtchekov/Kombat/blob/master/wiki/browseRef.png">
</p>

3. Make sure the reference to the dll has its "Copy Local" property set to false.

<p align="center">
  <img src="https://github.com/Kurtchekov/Kombat/blob/master/wiki/copyLocal.png">
</p>

4. Make your weapon (should be a class that inherits from Item class) implement any interface in the "Dynamic Interfaces.cs" file. An example:

`public class BraceSpear : Item, IDynamicAttackPower, IDynamicAttackKnockback {
}`

5. Have a look into the PlayerControlUtils class, it might already have some helper functions you need!