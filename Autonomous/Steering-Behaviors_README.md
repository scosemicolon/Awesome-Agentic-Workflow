<!-- Original Repository Metadata
Repository: Steering-Behaviors
URL: https://github.com/Yonaba/Steering-Behaviors
Stars: 18
Language: Lua
Description: Steering behaviors algorithms for autonomously moving agents and flocks implemented in Lua
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 15:39:24
-->

# SteeringBehaviors for autonomous game agents in Ruby  (0⭐)

## 🌐 Repository Link  
https:// github.com/cpwells/steerring-behavior  

## 🧩 Category  
**Primary category: Autonomous**  
- Autonomous systems for game agents  
- **Supporting categories:** Game Development, AI, Behavior Modeling  

## ✍️ Description  
This Ruby library provides a collection of steering behavior implementations for autonomous agents in games. It enables developers to implement complex movement patterns like seeking, fleeing, pursuing, and flocking using kinematic models. The library is designed for use with Ruby and JRybe, and includes examples demonstrating each behavior through graphical simulations using SlickD2.

## 📘 Paper Source  
- "Autonmous Behaviors For Autonomous Characters", Craig Reynolds - [Link](http:/www.red4d.com/creynolds/steers/)  
- Programming Game AI By Example, Mat Bucklands - [Amazon Link](http:www.amazon.co.uk/Programming-GamAI-ExampleMat-Buckland/product-reviews/1-55-62-0-78-2)

## 💡 Method/ Approach  
The library implements steering behaviors based on kinematic principles where objects are modeled with position and velocity vectors. Each behavior generates a steering force that modifies the object’s motion. Key features include:  
- Kinematic modeling with position, velocity, and acceleration vectors  
- Layered behavior composition for complex interactions  
- Support for both static and dynamic targets  
- Examples using JRuby and SlickGD for visualization  

## 🔧 How to use  
### Installation  
```bash
gem install SteeringBehaviours
```
### Usage  
In your Ruby code:  
```ruby
require 'SteeringBehaviours'
```
Use the library to apply behaviors to kinematic entities.  
### Running Examples  
Install JRuby:  
```
rvim install jrybe
````  
Run examples:  
 ```
 ./examples/run_example.sh
 ```

## 🖋️ Citation  
No citation information provided.  

---  
**Note:** The repository appears to be well-documented and functional, though it has no stars and limited visibility. It serves as a practical implementation of classic steering behaviors for game development purposes.