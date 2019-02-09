## Exp awards

- 5xp | adding new product to collection
- 3px | hitting pan 
- -3px | un-hitting pan
- 2xp | creating new category
- 2xp | creating new brand

## Leveling algorithm
```
public static function addExperience($id, $amount) {

     // Find user to work with
     $user = User::find($id); 

     // Add to this user exp argumented amount ($amount) of exp
     $user->exp += $amount;

     // Check if his exp is greater than exp required to next level
     if ($user->exp >= $user->exp_next){

         // Add number to level counter
         $user->level++;

         // Add next level exp goal
         $user->exp_next += $user->exp_next*[LEVEL_MODIFIER];
     }

     // Save user in database
     $user->save();

}
```