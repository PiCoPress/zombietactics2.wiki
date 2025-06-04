> Someone requested support for Minecraft 1.20.1, so I tried to port the code. However, it's not easy due to the following problems.
# Why?
1. I encountered a problem with MidnightLib for 1.20.1, which is used to display the GUI configuration menu. I should override the file-saving method to update config values, but it's static in 1.20.1. The reason I need to do this is that config variables used in the actual logic are separated from the field declaration on Fabric.
2. Forge modloader can't find the main class of the mod. I'm not sure why this is happening.
3. There are a lot of incompatible mappings and APIs between 1.21.1 and 1.20.1. Porting is a highly expensive thing.
4. ForgeGradle conflicts with Loom.

I need someone's help.