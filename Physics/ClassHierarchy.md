# Class Hierarchy

Detailed below is the general structure for the external API for
the physics engine. It is intended to roughly compare to Box2D's
design.

## General Considerations

All calculations done within the physics simulation are in MKS
(Meters, Kilograms, Seconds) and ignore any concept of pixels.
Translations must be done before rendering to properly represent
the game world.

## phy::World

`phy::World` contains all bodies and constraints represented in
the game world. The world provides efficient means of querying
the status of any bodies or collisions.

### Creating a world

The world must be initialized with values that specify basic physical
properties of the world and the general precision with respect to
calculations.

`phy::World(const Vec2 &gravity, uint32_t velocityIterations, uint32_t positionIterations)`

`velocityIterations` and `positionIterations` help specify the accuracy
of all calculations. Higher values will improve accuracy at the cost of
additional computation.

## phy::Shape

`phy::Shape` represents any geometric shape being represented in the world.
Shapes contain both the standard geometric properties that you would expect
and the physical characteristics they have. All shapes can be casted down
into one of the following derived classes.

### phy::PolygonShape

### phy::EdgeShape

### phy::CircleShape

## phy::Body

`phy::Body` represents any rigid body within the world. For efficiency
reasons, all bodies fall within a few major categories:

 - Static Bodies always have zero velocities for the duration of
   their life and must be moved manually. No static bodies can collide
   with each other. These are almost always environmental bodies.

 - Dynamic Bodies have a finite mass and variable velocity. While they
   can be manually moved, they are also moved during collision resolution.

Additionally, bodies are composed of multiple shapes. A `phy::Body`'s
physical characteristics are typically derived from the combination of
these shapes (friction, density, size).

## phy::BodySpec

`phy::BodySpec` contains all the information necessary to specify a body
in the real world.
