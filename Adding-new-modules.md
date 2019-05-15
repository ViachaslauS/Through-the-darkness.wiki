Welcome to the Game wiki!
# Creating a new level
every level of game implements GlobalWindow. 
He NEED <br>
1. Override method isLoaded(); to isLoaded() { return assetManager.update(); }
2. Override method getLoadProgress(); to getLoadProgress() { return assetManager.getProgress(); }
3. Override method managerLoad(). In this method loading textures in asset manager.
<br><br>
Values: 
* final RPG game, RPGWorld rpgWorld
* fonts, camera, viewport
* AssetManager assetManager - to loading all textures with second Thread. It is realize game loading
* hero, ai
* DamageDeal damageMaster. He is working on taking damage between entities.
* int mapCounter, centreMapCooord to false-large map
* float Time
<br><br>
Methods:
* Constructor must initialize assetManager, game, rpgWorld and use method "rpgWorld.setEnvironment(createEnvironment())" to creating all platforms. So damageMaster (set in construct rpgWorld).
* In method render(float delta) call method update(Time); updates camera coords, draws all textures
* BackgroundDraw() drawing 3 Map pictures on background
* update(float delta) method call damageMaster.update() to update attack collisions
<br>   He has react on player death, calling _hero.update(delta)_, _ai.update()_; _rpgWorld.world.step(your params)_
* method show() initialize all params 
* In method Array _Platform_  createEnvironment(); creating all platforms on this level.