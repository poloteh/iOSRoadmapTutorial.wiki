# Create scheme for different environment

Each environment should have two mode
 - Debug 
 - Release

To add a different scheme there are a few ways
 -  Add configurations and manage your scheme
 -  Add different targets

We will use the first method

### Select project and in the info tab duplicate the configuration, select the configuration and duplicate. 

Example:

![Screenshot 2019-05-06 at 7 47 11 PM](https://user-images.githubusercontent.com/12995269/57223307-2d2e4f80-7038-11e9-9840-8b2bae65fa43.png)

### Select the target and add a flag in active compilation conditions.
### If the environment is Staging then add STAGING,  this will use as PREPROCESSOR in code

![Screenshot 2019-05-06 at 7 50 44 PM](https://user-images.githubusercontent.com/12995269/57223338-459e6a00-7038-11e9-810c-b1ccb5683f20.png)

### Product Name and bundle Identifier

In build setting set your product name and bundle Identifier respectively

Example

AppName Dev(D)

****(D) means Debug Mode

AppName Stag

AppName



