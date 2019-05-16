# Add new skill
Image with sprites of skill need loading in level _managerLoad()_ method and get assetManager with this Texture in _Hero_ constructor, or load Texture in Hero constructor. This solution more logical, but only if Image has a little weight.
Need create new animation _(Your skill)Animation_ and initialize his with params _ANIMATION_SPEED*(1-entitieData.stats.ATKSPEED())_,_(Your skill)Frames or another. <br>
In int param _currentAction_  comments write new action, in method _switchAcion()_ add new case with _skillName_ action
<br>
So need create check input in method _checkKeys()_ with setting currentAction, currentAnimation,and call _yourSkill()_ method.
<br> In _yourSkill()_ method need add _if(refresh()) return_; after your actions and in end add frameFlip().