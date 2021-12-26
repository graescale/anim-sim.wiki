# Description

**Anim Sim** simulates hovering objects by building on pre-existing animation.

For step-by-step instructions please see [Usage](#usage).

# Before You Start...

## Why Anim Sim?

In order to get the best results from Anim Sim it's helpful to understand _why_ we need it in the first place. What exactly is the problem? What is Anim Sim meant to do. First, we need to define an important term so we're all on the same page.

### Hovering Objects

* A hovering object is any object whose position is _derived_ from its rotation.

A classic example is a helicopter; it moves simply by changing its orientation. (Eg. Rolling to the right (rotate Z) causes it to move to the right. Pitching down (rotate X) causes it to move forward.) In other words, its orientation _drives_ its position.

In animation, many objects besides helicopters can fall under the umbrella of _hovering_. There are obvious examples like drones, insects, hummingbirds and less obvious examples like, aeroplanes, dragons and even humans.

### The Problem?

The challenge for animators is to visualize and re-create the relationship between a hovering object's **position** and **orientation**. And herein lies the problem:

* The **position** is equal to the **2nd derivative** of the **orientation**.

Uh oh. Math.

Hold that thought. We've just identified the problem.

The relationship between a hovering object's **position** and **orientation** is mathematically defined. It's not ambiguous or up for discussion; it's governed by the laws of physics. The problem is that animators waste days of work trying to imagine, interpret and visualize something that:
1. is not open to artistic interpretation.
2. a computer can do, really, really fast.

### The Solution

**Anim Sim** merely leverages the computers computational power to calculate the relationship between **position** and **orientation** for animators so that they can focus on areas that _are_ open to artistic interpretation. Understanding that **position** and **orientation** are rigidly connected and can be calculated is all your really need to know to use the tool. Read on learn more about how it works or skip to the [Workflow](#workflow) section.

Imagine a helicopter hovering and still, its rotors creating an upward force equal to gravity's downward force. Now, imagine the helicopter is rotated forward, the rotors are now creating an upward force and a small forward force. This is the force that moves the helicopter and other objects like it forward. The more the helicopter rotates forward, the larger the forward force will be.

Recalling that Force = Mass * Acceleration (F = ma)  we can say:

* The helicopter's rotation is _proportional_ to its acceleration.
This is a key concept. A helicopter that is rotated forward will accelerate (continuously increase its speed) forward. 

We also know that **acceleration** is the rate of change or _derivative_ of **velocity**. 

And we know that **velocity** is the rate of change or _derivative_ of **position**.

So we can therefore say:
* **acceleration** is the _2nd derivative_ of **position**.

Let's recap:

* **Rotation** is proportional to **acceleration**
* **acceleration** is the _2nd derivative_ of **position**.

Therefore:
* **Rotation** is proportional to the _2nd derivative_ of **position**.




# Launching

In Maya, open the Script Editor and click:

`File > Source Script…`

Choose:

`../anim_sim_v0.4.py`

Run the following command in a Python tab in the Script Editor.

`anim_sim = AnimSim()`

# Overview

## Initialization

Select a single object and press the `Initialize` button to set the object as the target for future operations. The object’s name will appear next to the button to confirm the selection.

To change objects, select another object and press the `Initialize` button.

If the object has parent with transforms, choose the `Parent` radio button, select the parent object and click `Set Parent`. The parent object’s name will appear next to the button to confirm the selection.

## Parameters

**Plane**: Sets the 2D plane in which the object is moving.

**Scale**: Sets the object’s scale. Larger numbers indicate a larger scale.

**Smoothness**: Sets the amount of smoothness to apply to the translation animation in order to build rotation. Maya’s animation curves are deceptively pointy so translation curves must be smoothed before deriving rotation.
The Smoothness value must be an odd number.

**N.B. Anim Sim requires a pre/post roll equivalent to or greater than the Smoothness value relative to the current Time Slider range. Turn on ‘Auto Pre / Post Roll’ in order to automatically set the pre / post roll range.**

## Build

**Auto Pre / Post Roll**: Automatically sets the pre / post roll range so users don’t have to adjust the Time Slider.

**Rotation**: Creates an additive animation layer containing rotation curves in 2 axes (relative to the Plane parameter) named auto_rotation_layer.
*Pressing the Rotation button again will overwrite keys on the auto_rotation_layer.

**Translation**: Creates an additive animation layer containing translation curves in 2 axes (relative to the Plane parameter) named auto_translation_layer.
*Pressing the Translation button again will overwrite keys on the auto_translation_layer.

# Workflow

## Overview

Stop. Please read [Before You Start...](#BeforeYouStart...) before proceeding to the Workflow.

Anim Sim simulates a hovering object's motion by using pre-existing transformation (eg. translation) as an input to calculate and output its respective transformation (eg. rotation) on an animation layer. 

We know that a hovering object's **position** and **orientation** are connected; any change to one will require a





Rotation is built by first creating or editing an object’s translation and clicking the Build Rotation button. This will generate rotation curves on an automatically created auto_rotation_layer.
Translation is built by first creating or editing an object’s rotation and clicking the Build Translation button. This will generate translation curves on an automatically created auto_translation_layer.

Creating realistic hovering motion depends on an object’s translation and rotation being synchronized. After creating or editing translation keys, Build Rotation will match the rotation to the object’s current global translation. Likewise, after you create or edit rotation keys, Build Translation will match the translation to the object’s current global rotation.

To keep the rotation and translation synchronized, the general workflow follows a simple, repeatable pattern:

It is strongly recommended that you key the object’s translation and rotation on separate, dedicated animation layers.

## Usage

### Build Rotation

1. Animate an object’s translation (dedicated animation layer recommended).
2. Launch the tool. (You may also launch it before animating).
3. Select the object.
4. Press the Initialize button.
5. Verify the name displayed in the tool is correct.
6. Set desired parameters.
7. Verify that  Auto Pre / Post is checked **or** you have animated both pre and post-roll equivalent to or greater than the Smoothness parameter value and that the pre and post-roll are visible within the Time Slider.
8. Verify that the object’s local and global rotation values (i.e. parents, SRT controls, etc.) are a constant 0.
9. Press the Build Rotation button.
10. Enjoy the miracle of creation.
11. Adjust the translation animation as desired and repeat steps 6-10.

*N.B. AnimSim builds rotation curves based on the object's global translation. This includes translation on animation layers as well as point constraints.

### Build Translation

1. Animate an object’s rotation (dedicated animation layer recommended) (or build it with the Build Rotation button).
2. Launch the tool. (You may also launch it before animating).
3. Select the object. (Skip steps 3-5 if the object is already initialized)
4. Press the Initialize button.
5. Verify the name displayed in the tool is correct.
6. Set desired parameters.
7. Press the Build Rotation button.
8. Weep in silent awe.
9. Adjust the rotation animation as desired and repeat steps 6-8.

### Tips & Tricks

* Key translation and rotation curves each on separate, dedicated animation layers.
* Clicking either Build button will overwrite keys on the associated auto layer only for the time range you set. Keys outside the time range will not be affected.
* To keep your translation and rotation synchronized, try keeping the same smoothness value.
* Try putting specific actions (like performances and gestures) on separate animation layers to better organize your work.
* When you’re happy with the animation, try copying the rotation curves with offset to other parts of the rig (wings, thrusters, head, etc.) for a more integrated animation.

