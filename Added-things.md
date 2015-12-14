## VoxelizedMassActor

 - Generation of Mass images (.txt, .root, .mhd) for the calculation of dose in inhomogeneous volume.  
   `/gate/actor/[Actor Name]/enableMass      true`  
   Note : the unit of mass images is **kg**.

   This actor is a _3D matrix actor (Image actor)_ look at the OpenGATE official wiki for more informations.

## DoseActor

- Dose calculation in inhomogeneous volumes.

  For attached volume with subvolumes and for voxelized phantoms.

  Algorithms who can be used :
  - Volume weighting (by default)  
    `/gate/actor/[Actor Name]/setDoseAlgorithm       VolumeWeighting`
  - Mass weighting  
    `/gate/actor/[Actor Name]/setDoseAlgorithm       MassWeighting`
  - <del>Max. dose in volume</del> (removed)  
    <del>`/gate/actor/[Actor Name]/setDoseAlgorithm       VolumeMax`</del>

- Mass image (.txt, .root, .mhd) importation for Mass ponderation algorithm :  
  `/gate/actor/[Actor Name]/importMassFile         path/to/MassImage`

  **Important note :** If no mass image is imported when using the mass weighting algorithm, Gate will calculate the mass during the simulation and this can take a real lot of time !
  The solution is to use the _VoxelizedMassActor_ to generate the mass image one time for all.


## TLEDoseActor (experimental)

 - Dose calculation in inhomogeneous volumes with Mass weighting algorithm :  
   `/gate/actor/[Actor Name]/enableNewMass           true`
 - Mass image (.txt, .root, .mhd) importation for dose in inhomogeneous volumes :  
   `/gate/actor/[Actor Name]/importMassFile         path/to/MassImage`
 - DoseToWater calculation :  
   `/gate/actor/[Actor Name]/enableDoseToWater      true`  
   `/gate/actor/[Actor Name]/enableSquaredDoseToWater   true`  
   `/gate/actor/[Actor Name]/enableUncertaintyDoseToWater   true`  