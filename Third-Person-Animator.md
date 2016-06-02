The Third Person Animator is a custom static class used to animate third person characters and network characters. This allows you to play animation states using its name and layer. You can also change the animation layer weight to allow blending of different animations simultaneously.

##Functions

    ThirdPersonAnimator.Animate(string StateName , string LayerName);

    ThirdPersonAnimator.ChangeLayerWeight(string LayerName , float Value);

##Example:

    Public Class Example{
         
        Void PlayAnimation(){
     
              ThirdPersonAnimator.Animate("jump","base");
     
        }
     
        Void ChangeLayer(){
    
              ThirdPersonAnimator.ChangeLayerWeight("base",1);
     
        }
    
    }