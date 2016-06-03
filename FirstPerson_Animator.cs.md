The First Person Animator is a custom static class used to animate first person characters. This allows you to play animation states using its name. This is useful if you need to play a single animation using animation events etc.

##Functions

    FirstPerson_Animator.Animate(string StateName);

##Example:

    Public Class Example{
         
        Void PlayAnimation(){
     
              FirstPerson_Animator.Animate("jump");
     
        }
    
    }