# in-class-activities
## W1
### Activity 1
We learned how to use Unity as well as how to save the assets to Github. We also learned to upload 
our games onto itch.io.

### W2

1. Why are the r, g, and b variables floats instead of ints, bools, or strings?

These three variables are floats because they need to be values between 0 and 1 which are decimals. An int wouldn't work because ints are used for whole numbers and bools are for true and false values.

2. Why is the _bounce variable an int instead of a float, bool, or string?

The _bounce variable is an int instead of float, bool, or string because the bounce variable counts the amount of times the ball bounces. The amount of time it bounces can't be a float because floats are used for decimals. It can't be a bool because that would be true or false and would not be able to count the number of bounces. A string would also not work because integers are needed to count the bounces and strings are used for things like names and labels.

3. The error you got after Step 4 of Part 2 told you something useful about why that line of code was broken- what was it?

The error message I got after step 4 is "; expected", to help the programmer realize that they have to add a semi-colon.

### W3

Activity 1: TABLE NUMBER 6
1. RETURN: string, PARAMETERS: friendship level which could be a float and a flag that would be a boolean

    public string GetResponse (float friendshipLevel, bool knowsSecret){
        
    }

2. RETURN: No return (void), PARAMETERS: Sanity level which could be float

    public void name SetLightDimness (float sanityLevel){

    }

3. RETURN: Boolean, PARAMETERS: time which could be float

    public bool DidPlayerHitBeat (float timeHit){

    }

Activity 2:

Classes are the recipe to making a cake which could be the component. Member variables are the ingredients themselves. And methods are what the cake can do (be sliced, eaten).



Activity 3:

I think the reason the ball is getting extremely bright is because we are multiplying the ball's color value by another value. This is causing an increase in the color value which is making it brighter. The value is increasing because in the GetColorMultiplier method, the return value is 1.5 if the average speed is greater than the threshold.

### W4

TABLE 6

1. We agreed that we should use the ridigbody for the ball and the cat because those were the two things that needed physics like elements to them unlike the goal which just needed to stand still. We checked the trigger on the goal which ensured that the ball could pass through it rather than be blocked by it.

2. I tested my game in between steps so at the end it did work! However, I did run into some issues while doing the steps. For step 4, I accidentally did the _goalVFX.Play() outside of the MadeGoal() method which caused an error. When I tried putting it inside the method instead it started to work!


### W5 (week 6)

Plan for creating a class

The member variables we need are move speed and the cat’s position. Some methods we need are Start() and Update(). These methods should be able to set the deer’s position at the beginning. We also need to get the position of the cat. 

### W7

Resources Doc! --> https://docs.google.com/document/d/1kR28s3UFUojYeTBAymLJ1hQA6LlfCwT3vaz3uHdMohE/edit?tab=t.0 

Plan
Member variable speed that should should be serialized field
Method to make the bat stop following the player. Probably need to disable a component. 
Method to make bat start again. Probably need to enable a component.
Need to get transform of cat to make bats move to it.

### W8

The issue with the original code for step 2 was that the muskrat was moving using the global position rather than in the local position of the muskrat. I used translate instead of postiton and now it moves through the local position.

### W9

For my final I am doing the 2D option! In class today I was able to make some of the game objects for the items that the player can kick. I also started to add a new tilemap to create the background environment.

### W10
Diagram!:
<img width="1645" height="1373" alt="IMG_C5957CEA29EF-1" src="https://github.com/user-attachments/assets/8f39b20a-4a7c-4476-8d3c-d5b788c27784" />

During class I was able to get the mechanic where the items go flying when kicked to work!


## Open-Source Assets
### W1
- Animals: https://assetstore.unity.com/packages/3d/characters/animals/animals-free-animated-low-poly-3d-models-260727 
- Low-poly environment: https://assetstore.unity.com/packages/3d/environments/landscapes/low-poly-simple-nature-pack-162153 
