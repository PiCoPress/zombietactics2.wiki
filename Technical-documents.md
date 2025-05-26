WIP

# Common side
- attachments
  - FindTargetType: An enum that includes SIMPLE, LINEAR, INTENSIVE, OVERLOAD
  - MiningData: Mutable data class used in BreakBlockGoal
  - MiningRoutines: The sequences to break around blocks
- commands
  - CommandSumZ: It simply spawns N zombies
- goals
  - BreakBlockGoal: An abstract class of goal to implement complex mining behaviors
  - mining
    - DestroyBlockGoal: A goal to Break specific blocks
    - MonsterBreakBlockGoal: Activates if zombies can't create a path to reach a target
  - move
    - AvoidEnemyGoal: Avoid if zombies can't win a target 
    - SelectiveFloatGoal: Zombies float and sink only when certain cases
    - ZombieGoal: Enchanced ZombieAttackGoal
  - target
    - DamagedByGoal: A class to fix some bugs
    - FindAllTargetsGoal: Scan all possible targets within their follow range
    - GoToWantedItem: Search desired types of items
- impl
  - IMain: MOD_ID is in here
  - Plane: Stuff
    - .
- mixin
  - .
- util
  - Tactics
    - getRelativeRotation: A method to get a rotation relative position
    - ItemUtil: Item utility class
      - .
    - World: Useful when manipuplating a world
      - .
    - Heuristic
      - .

# Client side
- Fabric
  - Main
  - FabricConfig
  - ModMenuImpl: Just for Modmenu
- NeoForge
  - Main
  - NeoForgeConfig