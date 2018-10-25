# Neutron Track Length Estimator (nTLE)

The neutron Track Length Estimator (nTLE) is a dose calculation method designed to speed up the neutron dose calculation in voxelised volumes. This method based on the low energy photons TLE method, allows the calculation of the total neutron dose  in a volume by calculating the neutron kerma  as well as the secondary neutron dose deposited by prompt gamma resulting from neutron interactions (such as the 2.2 MeV gamma resulting from the thermal neutron capture in soft tissues). This method has been mainly developed for the estimation of the secondary neutron dose deposited in the patient tissues, during radiotherapy treatment.

## Use

The nTLE dose actor is very similar to the classical dose actor or TLE dose actor. This actor can be attached to a voxelised or unvoxelised volume. However a better gain would be obtained in volumes with a small resolution.

The following commands allow to create the actor, attach it to a voxelised volume with its resolution, and save the resulting 3D dose distribution:  
```
/gate/actor/addActor NTLEDoseActor       NTLE  
/gate/actor/NTLE/save                    {output}/NTLE{.txt/.root/.mhd}  
/gate/actor/NTLE/attachTo                {volume name}  
/gate/actor/NTLE/stepHitType             random  
/gate/actor/NTLE/setResolution           {x} {y} {z}  
```

The following commands allow to choose which dose contribution and associated dose uncertainty map must be saved :  
```
/gate/actor/NTLE/enableDose              true  
/gate/actor/NTLE/enableSquaredDose       true  
/gate/actor/NTLE/enableUncertaintyDose   true  
```

The following command allows enabling the gamma dose correction in order to get the total dose deposited by the neutron interaction ie directly deposited by the secondary charged particles and indirectly deposited by the secondary photons created by the neutron interaction in the tissues:  
`/gate/actor/NTLE_TLE/enableDoseCorrectionTLE true`  
When disabled  (set as “false”), the calculated dose corresponds only to the neutron kerma (ie first collision dose). 

## Kerma and mass attenuation coefficients database

Neutron kerma and photons  mass attenuation coefficients required for neutron dose calculation are available respectively in the _GateKermaFactorDatabase.h_h and _GateNTLEMuEnDatabase.hh_ for the following materials  **which have to be defined exactly with the following name both in the material database, and in the “.mac” files :**  

| Material type                 |     Material name to be used                           | Density [g.cm⁻³] |
| ----------------------------- | :----------------------------------------------------: | ---------------: |
| Hydrogen                      | "G4_H" or "Hydrogen"                                   | 8.3748e-5        |
| ICRU soft tissue(4 materials) | "G4_TISSUE_SOFT_ICRU-4" or "Soft_Tissue_ICRU"          | 1.03             |
| Striated muscle               | "G4_MUSCLE_STRIATED_ICRU" or "Muscle_Skeletal_ICRP_23" | 1.04             |
| Lung                          | "G4_LUNG_ICRP" or "Lung_ICRP_23"                       | 1.04             |
| Lung tissue substitute        | "Griffith_Lung_ICRU"                                   | 0.26             |
| Cortical bone                 | "G4_BONE_CORTICAL_ICRP" or "Cortical_Bone_ICRP_23"     | 1.92             |
| Urinary bladder (empty)       | "Urinary_bladder_empty_Adult_ICRU46"                   | 1.05             |
| Skin                          | "Skin_Adult_ICRU46"                                    | 1.09             |
| Adipose tissue                | "Adipose_tissue_Adult_1_ICRU46"                        | 0.97             |
| Testis                        | "Testis_Adult_ICRU46"                                  | 1.04             |
| Lymph                         | "Lymph_Adult_ICRU46"                                   | 1.03             |
| Blood                         | "Blood_Adult_ICRU46"                                   | 1.06             |
| Skeleton cartilage            | "Skeleton_cartilage_Adult_ICRU46"                      | 1.1              |
| Skeleton spongiosa            | "Skeleton_spongiosa_Adult_ICRU46"                      | 1.18             |
| GI tract                      | "GI_track_intestine_Adult_ICRU46"                      | 1.03             |
| Air                           | "Air_ICRU" or  "G4_AIR" or "Air"                       | 1.20479e-3       |
| Vacuum                        | "G4_Galactic" or "Vacuum"                              | 1e-25            |

It is possible for the user to add the coefficients of new materials through a 3 steps process:
1. adding the composition in the material database
2. adding the kerma and mass attenuation coefficients respectively in the _GateKermaFactorDatabase.hh_ and _GateNTLEMuEnDatabase.hh_.
3. adding an “else if” condition in the _GateKermaFactorHandler.cc_ class, in the SetMaterial method such as :  
```
else if (name == "material_name") {  
    kfTable = material_kerma_factor_table_name;  
    MuEnTable = material_mass_attenuation_coeffcient_table_name;
}  
```

For more information about the implementation of the method, please refer to the paper:  
> H. Elazhar, T. Deschler, J. M. Letang, A. Nourreddine, and N. Arbor, “Neutron track length estimator for GATE Monte Carlo dose calculation in radiotherapy,” Phys. Med. Biol., May 2018.