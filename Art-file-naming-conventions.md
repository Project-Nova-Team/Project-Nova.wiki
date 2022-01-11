This page contains information on the naming conventions for art source files.

I'm going to be picky because in real work environments these standards will be enforced (probably to an even stricter degree!)

# Meshes

General rules of thumb:

- Every word needs to start with a capital letter
- All meshes must be exported as an FBX file type
- All meshes should follow the one object, one export file rule. That means if an asset is split into multiple parts, each part should be exported as a separate file.
- All meshes must be named with their respective prefix labeled below
- If there are multiple variants of one type of object (like several versions of crate object), they need a number suffix (_01, _02, etc...)
- If a single asset is comprised of multiple objects (like a door), each part should be prefaced by which asset it belongs to (see examples below)
- Additionally, if a single asset is comprised of multiple "chunks" of assets (interior, exterior, think the space ship), that should also be prefaced. Generally these chunks should be defined by a collection of objects that all use one material. (For example, the ship body and wings use one material so I will define those as one chunk)

| Type of mesh  |  Prefix |
| ------------- | ------------- |
| Static (not rigged)  | SM_<MeshName>  |
| Skeletal (rigged/animated)  | SK_<MeshName>  |

| Example object(s)  |  Example name |
| ------------- | ------------- |
| A radio | SM_Radio  |
| Several crates | SM_Crate_01, SM_Crate_02, etc...  |
| The frame of the large door | SM_LargeDoor_Frame |
| The wings of the space ship | SM_Ship_Exterior_Wings |
| A chair inside the space ship | SM_Ship_Interior_RightChair |
| A gorm | SK_Gorm |

# Textures

General rules of thumb:

- Every word needs to start with a capital letter
- All textures must be a .png file type
- All textures are prefixed with T_
- Textures should be named with the asset they belong to in the same convention as meshes
- All textures are suffixed by their respective type (see below)

| Type of texture  |  Suffix |
| ------------- | ------------- |
| Base Color / Diffuse / Albedo  | _D |
| Emission | _E |
| Normal | _N |
| OcclusionRoughnessMetallic | _ORM |
| Ambient Occlusion | _AO |
| Roughness | _R |
| Height | _H |
| Specular | _S |
| Metallic | _M |

| Example Texture | Example name |
| ------------- | ------------- |
| Diffuse map for a large door | T_LargeDoor_D |
| Normal map for ship interior | T_Ship_Interior_N |
| OcclusionRoughnessMetalic for a gorm | T_Gorm_ORM |

# Materials

General rules of thumb:

- Every word needs to start with a capital letter
- All materials are prefixed M_
- Materials should follow identical naming conventions for the textures and meshes they are used on

| Example Material | Example name |
| ------------- | ------------- |
| Material for large door | M_LargeDoor |
| Material for ship interior | M_Ship_Interior |
| Material for a gorm | M_Gorm |