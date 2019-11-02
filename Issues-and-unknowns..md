**Issues/Unknowns (Could use some help with)**
- How are chunks linked to files? Some chunks start in different files and currently I guess which one is correct. This is however an issue with some files like global.dict which includes additional files with more textures, font data, and more.
- How do materials work? They load in the start of the model section. Though i have no idea how it uses that data and understands how to use it.
- How do multiple file tables work? Most of the time they include duplicate entries. Some entries adjust the offset slightly. 
- What does the chunk info data at the start of the file do? Do they somehow affect file tables?
- How can Havok files be ripped? They use 2015 SDK, but tools give version issues with some classes.
- Why do astc_6x6 textures often break? Does something control the block height manually?
- How do bones connect to each other? I don't see any sign of indices to connect to.
