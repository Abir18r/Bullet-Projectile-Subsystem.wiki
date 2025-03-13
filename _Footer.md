# Advanced Bullet Projectile System

## Overview
This system provides a robust, high-performance bullet projectile simulation for Unreal Engine. It uses the **Gameplay Ability System (GAS)** for hit notifications and features advanced physics calculations, including penetration, ricochet, and drag force. 

## Features
- **Bullet Handling:** Manages bullet movement, hit detection, and physics interactions.
- **Penetration & Ricochet:** Determines whether a bullet penetrates or bounces based on velocity and material properties.
- **Wind Effects:** Adjusts trajectory based on nearby wind sources.
- **Debugging Tools:** Visualizes projectile path and impacts for development.
- **Subsystem Architecture:** Centralized handling of projectile instances.

## Components

### 1. `FBulletProjectileHandle` (BulletProjectileHandle.h & .cpp)
Handles individual bullet movement, collision detection, and interaction logic.
- **Functions:**
  - `ProjectileInitialize(UWorld* World)`: Initializes projectile velocity and effects.
  - `PerformBulletProjectile(float DeltaTime, const FVector& Wind)`: Moves bullet and checks for impacts.
  - `HandlePenetration() & HandleRicochet()`: Processes physics-based interactions.
  - `ComputeGravityAndDeceleration()`: Adjusts bullet velocity due to air resistance and gravity.

### 2. `UBulletProjectileSubsystem` (BulletProjectileSubsystem.h & .cpp)
Manages all active bullets, updating their movement each tick.
- **Functions:**
  - `FireProjectile()`: Spawns a new bullet instance.
  - `PerformProjectileStep()`: Updates individual bullet states.
  - `GetWindSourceVelocity()`: Retrieves wind velocity affecting bullet trajectory.

### 3. `UProjectileData` (ProjectileData.h & .cpp)
Stores bullet properties such as speed, mass, and lifespan.
- **Key Properties:**
  - `ProjectileParams`: Defines bullet speed, mass, and lifespan.
  - `ParticleData`: Stores visual effects for projectiles.
  - `DebugData`: Enables debugging visualization.

### 4. `UPhysMaterialDataAsset` (PhysMaterialDataAsset.h & .cpp)
Defines material penetration properties.
- **Key Properties:**
  - `SurfacePropertiesMap`: Maps physical surfaces to penetration data.
  - `MinVelocityToPenetrate`: Threshold velocity required for penetration.

## Usage
1. **Setup a projectile data asset (`UProjectileData`)** with appropriate physics properties.
2. **Call `FireProjectile()`** from `UBulletProjectileSubsystem` to launch a bullet.
3. **Customize materials (`UPhysMaterialDataAsset`)** to control penetration behavior.
4. **Enable debug options** to visualize projectile behavior during development.

## How to Use
# C++:

1. **Include the subsystem header:**
   ```cpp
   #include "BulletProjectileSubsystem.h"
   ```
2. **Obtain a reference to the subsystem:**
   ```cpp
   UBulletProjectileSubsystem* ProjectileSubsystem = GetWorld()->GetSubsystem<UBulletProjectileSubsystem>();
   ```
3. **Define launch parameters and fire the projectile:**
   ```cpp
   FVector StartLocation = Instigator->GetActorLocation();
   FTransform LaunchTransform(FRotator::ZeroRotator, StartLocation);
   ProjectileSubsystem->FireProjectile(Instigator, 1, BulletData, {}, LaunchTransform, OnBulletProjectileHit, OnBulletHitImpact, OnBulletHitRicochet);
   ```
## Blueprint Implementation:
![Bullet Projectile Blueprint Implementation](https://github.com/Abir18r/Bullet-Projectile-Subsystem/blob/main/Images/BPS_Implementation_001.png)



## Debugging
- **Enable `bDebugPath`** in `FProjectileDebugData` to visualize bullet trajectory.
- **Adjust `ImpactRadius`** to highlight impact points.
- **Use `DrawDebugLine()`** calls for real-time debugging.

## Dependencies
- Unreal Engine GAS (Gameplay Ability System)
- Niagara for particle effects
- WindDirectionalSourceComponent for wind simulation

## Future Enhancements
- Improved bullet spread calculations
- Advanced material-based deformation effects
- Optimized memory management for high bullet counts

## Support

For support, Join Discord Server https://discord.gg/7nZ5UjE6

---
**Author:** Md Rahat Chowdhury

