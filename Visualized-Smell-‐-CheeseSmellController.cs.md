In our game, we enhance immersion and realism by visualizing smells within the game world. This section outlines how we achieve the visual representation of smells.

## Implementation Principle
Visualized smell is simulated by generating particle effects to mimic the diffusion and propagation of smells within the game world. We utilize Unity's Particle System component to create smell particle effects and trigger and control their generation and presentation based on specific conditions and scenarios.

## Implementation Details
In the  [CheeseSmellController](https://github.com/Jordan-Teaching-Technologist/Team-B/blob/main/Assets/Scripts/Player/Cheese/CheeseSmellController.cs) script, we define the following key functionalities to implement visualized smells:

* `smellParticlePrefab`: The prefab for odor particles used to generate smell effects under normal circumstances.
* `smellEverywhere`: The particle system used to generate smell effects when wind is present.
* `GenerateSmellRPC` method: A remote procedure call method to generate smell effects based on different scenarios.
* `setFan` method: Used to set whether there is an exhaust fan effect and specify the position of the exhaust fan.
* `SetFanEffect` method: When an exhaust fan is nearby, adjust the behavior of smell particles based on the position of the exhaust fan.

## Usage
In the game, the generation of Cheese's smell effect is automatically managed by the CheeseSmellController script. Depending on different conditions and scenarios, such as wind or proximity to an exhaust fan, the game will automatically call corresponding methods to generate and control the presentation of smell effects.

## Considerations
When using visualized smell effects, it's important to consider the following:

* Control the frequency and range of smell effect generation to avoid excessive performance consumption and impact on gameplay experience.
* Consider the interaction of smell effects with other game elements, such as the player's perception range and the speed of smell diffusion, to enhance the game's realism and playability.

By considering these points, you can better understand and utilize visualized smell effects to add more fun and experience to the game.
