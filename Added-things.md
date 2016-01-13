## DoseActor

* Dose actor modification for inhomogeneous volumes and voxelized phantoms.

   Algorithms who can be used :
  * Volume weighting (by default)  
    `/gate/actor/[Actor Name]/setDoseAlgorithm       VolumeWeighting`
  * Mass weighting  
    `/gate/actor/[Actor Name]/setDoseAlgorithm       MassWeighting`
  * <del>Max. dose in volume</del> (removed)  
    <del>`/gate/actor/[Actor Name]/setDoseAlgorithm       VolumeMax`</del>

### Mass image import/export

Mass images (.txt, .root, .mhd) are used by the mass ponderation algorithm.  
They can be :
* Exported with :  
  `/gate/actor/[Actor Name]/exportMassImage         path/to/MassImage`
* Imported with :  
  `/gate/actor/[Actor Name]/importMassImage         path/to/MassImage`

  **Important note :** If no mass image is imported when using the mass weighting algorithm, Gate will calculate the mass during the simulation and this can take a lot of time !
  The solution is to use the command _exportMassImage_ to generate the mass image one time for all and import it with _importMassFile_.


## Limitation

### With voxelized phantom
  * MassWeighting algorithm work with phantoms imported with _ImageRegularParametrisedVolume_ and _ImageNestedParametrisedVolume_.  
  * For now it's not possible to choose an actor resolution smaller than the phantom's resolution.  
  * It is mandatory to attach directly the phantom to the actor.

### With volume geometry
  * The dosels resolution must be reasonably low otherwise the time of calculation can be excessively long !
(and can need a lot of memory !)

## <del>VoxelizedMassActor</del> (merged with DoseActor)

 <del>- Generation of mass images (.txt, .root, .mhd) of a given volume for the calculation of dose in inhomogeneous volume.  
   `/gate/actor/addActor VoxelizedMassActor           [Actor Name]`  
   `/gate/actor/[Actor Name]/enableMass      true` _(activated by default)_  
   Note : the unit of mass images is **kg**.

  <del>**Important note :** Depending on the complexity your simulation's geometry, the mass calculation can take a lot of time !

   <del>This actor is a _3D matrix actor (Image actor)_ look at the OpenGATE official wiki for more informations.</del>

## TLEDoseActor (experimental - not in the pull request)

 - Dose calculation in inhomogeneous volumes with Mass weighting algorithm :  
   `/gate/actor/[Actor Name]/enableNewMass           true`
 - Mass image (.txt, .root, .mhd) importation for dose in inhomogeneous volumes :  
   `/gate/actor/[Actor Name]/importMassFile         path/to/MassImage`
 - DoseToWater calculation :  
   `/gate/actor/[Actor Name]/enableDoseToWater      true`  
   `/gate/actor/[Actor Name]/enableSquaredDoseToWater   true`  
   `/gate/actor/[Actor Name]/enableUncertaintyDoseToWater   true`  