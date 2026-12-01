# Ready, Set, Race! | Educator Guide

![Banner](/static/tutorials/ai-race/racebanner.png "AI race")

The **[Ready, Set, Race!](https://aka.ms/ai-race)** tutorial introduces students to Artificial Intelligence (AI) through a fun game-based learning approach. Students will train an AI bot to drive a race car based on data from their own driving patterns. They can then compete against the AI bot in a race!

## Lesson overview

**For:** students between the ages of 8 and 15 years old

**Time:** 45 minutes including game play

**Experience:** No previous coding background required

**Technology Requirements:**
- A desktop, laptop, tablet, or Chromebook with internet access
- Chrome or Edge browsers preferred
- Access to the [MakeCode Arcade](https://arcade.makecode.com) website.  Test domains here: https://arcade.makecode.com/domains

Note: this tutorial does not use generative AI and students will not be exposed to an AI chatbot through this experience.

**Educator Materials:**
- [Educator Guide download](https://1drv.ms/w/c/416406873cb120ab/IQATrQoyuJJHRaMPY8uZv7yWAShlClq24qtHlrjnCg2h4C4?e=b3lBdO)
- [Educator Presentation](https://1drv.ms/p/c/416406873cb120ab/IQDYvFh_BPMrRax_e0XjA97GASQb5317sILWzzG-aWDK3FI?e=UeA5wl)
- [Certificate](https://1drv.ms/b/c/416406873cb120ab/IQBWn0r9bzWAQbZZ3UBIchuwAfWQFNi0z791JgsGCjSx-sg?e=gv0OQX)

## Learning Outcomes

By the end of this lesson, students will be able to:

- Understand what Artificial Intelligence refers to.
- Explain imitation learning as a type of machine learning in which a model learns from examples or demonstrations.
- Describe the role of training data in an AI system, recognizing that their steering, acceleration, braking, and other driving actions become examples the AI learns from.
- Interpret a visualization of training data, using the Memories chart to identify patterns
- Make predictions about AI behavior based on its training data.
- Train and test an AI model through an iterative process, observing its behavior and trying a new set of training examples to improve performance.
- Evaluate how the quality and variety of training examples affect AI performance.
- Investigate AI generalization by testing how a model trained through one set of experiences performs in different racing environments or on different tracks.

## Key vocabulary

- **Artificial Intelligence (AI)** - the ability of a computer or robot to appear to think and act like a human.
- **Imitation Learning** - a type of machine learning where a model learns how to act from demonstrations, such as a player's driving examples. This approach is widely used in robotics, autonomous driving, and control tasks.
- **Training data** - information used to teach machine learning models how to recognize patterns, make predictions, or perform tasks.
- **Model** - the part of the program that uses what it learned from training data to make a decision in a new situation.
- **Training & Testing** - collecting data, training an AI model and testing it is an iterative process.  To get the best models, students should expect to go through the process of training and testing multiple times.
- **Prediction** - the model's answer for a new situation. In this game, it's deciding which controls to use next.

## How the racing AI works

**Why is this AI?** The bot learns how to drive from your examples. Instead of following a rule like "always brake at this corner," it looks for situations similar to the one it's in and uses your examples to decide what to do. Two players can teach it on the same track and get different driving behavior without changing any code. That's **imitation learning**, a kind of machine learning. It isn't generative AI.

### What the bot records

The game records examples about ten times a second while you're driving. It also records quick changes to the pedals, like a tap on the brake, that might fall between those samples. It skips time spent waiting at a stop. Each example is like a note that says, "Here's what was happening, and here's what you did."

- **The situation:** How fast the car is going (forward or backward), whether it's on or off the road, and how far it is from the center. The game also checks which way the car is pointing compared with the road, how far it would need to turn to aim at a point ahead, and how the road bends nearby and farther ahead.
- **Your action:** Whether you steered left, right, or didn't steer, and whether you accelerated, braked, reversed, or coasted.

The **Memories** chart shows those examples by speed and how far left or right the car would need to turn to aim toward the road ahead. The colors show which action you took. The chart doesn't show everything the bot checks, such as whether the car was off the road.

### How the bot chooses a move

When the bot drives, it measures the same things about its own car. It looks up the five closest matches for steering and does a separate search for the five closest matches for the pedals. Each match votes for the action you took, and closer matches get a stronger vote. The two votes are separate so the bot can turn and brake at the same time. For steering, it pays extra attention to where the car is pointing. For the pedals, speed matters most.

For example, if the bot approaches a bend quickly and your closest examples show you braking, it's likely to brake too. This method is called **weighted k-nearest neighbors**. The game code sets the rules for comparing situations and for how the car moves. The model stores your examples and uses them to pick the controls. It doesn't replay your lap, use a neural network, or call an online AI service to make its decisions.

### What the bot can and can't learn

The bot can copy mistakes, and it may struggle with tighter bends or off-road situations you didn't demonstrate. It can try a new track because it compares situations, not a list of positions on the original track. Watching or racing the bot doesn't teach it anything new; driving another teaching lap replaces the previous examples.

**Try it:** Teach one lap without braking much and watch the bot at a corner. Then teach another lap on the same track, braking before that corner, and compare what the bot does. The code and track stay the same; only the training examples change.

Want to see the code? [Read the model on GitHub](https://github.com/riknoll/racing/blob/v0.2.1/ai/driver.ts).

## CSTA Standards Alignment

- E4-ALG-ML-02: Analyze relationships between the properties of training data and a machine learning model's output.
- E3-ALG-ML-02: Investigate how a machine learning model can change when new data is added to a training set.
- E5-ALG-ML-02: Train a machine learning model to make a classification or prediction.
- MS-ALG-PS-05: Use an AI tool to generate outputs that assist in solving a computational problem.
- MS-ALG-ML-08: Evaluate the features and limitations of a machine learning model.

## Driven by STEM curriculum tie-in

This activity is part of a broader **[Driven by STEM](https://aka.ms/drivenbystem)** curriculum which helps students, and especially girls, explore how STEM shapes the world of motorsports. Through hands-on learning, role models, and real-world connections, the curriculum is designed to spark curiosity, build confidence, and open new possibilities. Driven by STEM is made possible through the partnership between Microsoft and the Mercedes-AMG PETRONAS F1 Team. 

After completing the **Ready, Set, Race!** Hour of AI activity, a good next step is to explore the following Driven by STEM modules:
- [Aerodynamics](https://www.drivenbystem.com/curriculum#aerodynamics) – explore how speed, resistance, and design choices affect performance
- [Composites](https://www.drivenbystem.com/curriculum#composites) – discover how material choices affect performance, durability, and design
- [Inspection & Quality Assurance](https://www.drivenbystem.com/curriculum#inspection) – investigate how precision, testing, and attention to detail support race-day success
- [Finance](https://www.drivenbystem.com/curriculum#finance) – understand how strategy and decision-making influence results on and off the track
- [Driven by STEM Skillmap](https://arcade.makecode.com/--skillmap#github:asmeets/driven-by-stem/skillmap) – build a race car using MakeCode

## Tutorial Steps

#### Learn to drive

Students will gain familiarity with the driving controls by following a short tutorial. <br/>

![Learn to Drive](/static/tutorials/ai-race/learntodrive.png "Learn to Drive")

#### Train an AI

Students will drive around the race track collecting data points that will be used to train an AI bot. <br/>

![Train AI](/static/tutorials/ai-race/teachai.png "Train AI")

#### View data

Students will analyze the data in the Memories chart. <br/>

![View data](/static/tutorials/ai-race/viewdata.png "View data")

#### Test AI

Students will watch as their AI drives the car around the track using the data it was trained on. They have the option to go back and train again if they are not happy with their AI bot's performance. <br/>

![Test AI](/static/tutorials/ai-race/testai.png "Test AI")

#### Pick your car and design your team logo

Students can pick a car to race and design their team's logo. <br/>

![Design](/static/tutorials/ai-race/carlogo.png "Design car and logo")

#### Add Music

Compose some background music for the race. <br/>

![Music](/static/tutorials/ai-race/music.png "Music")

#### Set Player to Race

Set the player as the driver racing against AI. <br/>

![Set Player](/static/tutorials/ai-race/setplayer.png "Set Player")

## Classroom Discussion Questions

### Training data

- Which of your driving actions became training examples for your AI bot? 
- What might happen if you only demonstrated acceleration and never braking?
- What patterns do you notice in the Memories chart? 
- How might those patterns help explain your bot’s driving?
- Would more training examples always make the bot better? 
- Why might the quality and variety of examples matter?
- If your bot keeps making the same mistake, what new driving examples would you collect?

### AI Generalization

- Predict how your bot will perform on a track it has not seen before. 
- What features of the new track might make driving easier or harder?
- If your bot succeeds on its training track but struggles on a different track, what does that tell you about what it learned?
- What variety of driving experiences might help the bot handle new tracks? 

## What's Next?

After completing the tutorial, students can continue experimenting with their racing game.

They can change the design of their car using the **choose color** block. <br/>

![Choose color](/static/tutorials/ai-race/choosecolor.png "Choose car color")

They can try racing on different tracks. <br/>

![Tracks](/static/tutorials/ai-race/tracks.png "Racing tracks")

They can continue training their AI bot on different race tracks. <br/>

![Continue training](/static/tutorials/ai-race/continuetraining.png "Continue training")

To simply play the game, use the **start racing game** block <br/>

![Game](/static/tutorials/ai-race/playgame.png "Play game")

When students are finished with **Ready, Set, Race!** consider using one of the other **[Driven by STEM](https://aka.ms/drivenbystem)** curriculum lessons, or encourage them to complete another MakeCode Arcade tutorial or skillmap on their own.

- [Joy of Bubble Popping Tutorial](@homeurl@#tutorial:/tutorials/bubbles)
- [Basketball Dunk Tutorial](@homeurl@--skillmap#docs:/tutorials/dunk)
- [Bug Arena Skillmap](@homeurl@--skillmap#docs:/skillmap/bug-arena)
- [Monster Truck Racer Skillmap](@homeurl@--skillmap#docs:/skillmap/racer)
