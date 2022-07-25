# FOC Motor Control
What *is* a motor? How are they driven? What the heck is FOC??? All of this an more will be answered in this section.

## What is a motor?
A motor is an electromechanical device that can convert electrical to mechanical energy and vice versa.

Motors consist of two main parts, the **Stator** and the **Rotor**.

The stator *stays* in place while the rotor *rotates*.

The rotor is pushed and pulled on by the stator through electromagnetic forces.

The simplest analogy of all motors is the "carrot on a stick". The stator is the carrot, and the rotor is the donkey. The stator generates magnetic fields slightly ahead of the rotors, and as the rotor spins to align itself with the stators magnetic field, the stator moves its magnetic field forward to stay just barely out of reach.

As you may be able to see, if this sequence is repeated, the rotor will continuously spin.

## How are they driven?
There are many different types of motors, and each type requires different circuitry. The type of motor we will focus on is **Brushless DC Motors** (BLDC), specifically **Permanent Magnet Synchronous Motors** (PMSM).

That's a lot of words, let's break the names down.

Some motors have *brushes* inside, which touch contacts as they spin to [commutate]() the motor. Other motors don't have brushes, so they are dubbed *brushless*. Brushed motors essential drive themselves, as the mechanical action of spinning passively commutates the motor. Brushless motors require external circuitry to control the currents through the [phases]() of the motor.

*Permanent magnet* indicates that the rotor of the motor does not have electromagnets in it (like [induction motors]()), but instead has permanent magnets in it.

*Synchronous* indicates that the driving circuitry must be synchronous with the motors rotation. Brushed motors only need a DC supply to spin, which is an asynchronous process. but PMSM motor drivers need to time the commutation with the position or velocity of the motor.

## What is FOC?
FOC is a very advanced topic, and I find it difficult to explain well in this format. Luckily, [SimpleFOC]() (the library we use in our motor controllers to do FOC) has pretty good explanations of FOC and how it works [here]().

## Vocabulary
- Commutate: *The action of actively driving a motor in discrete steps, causing it to rotate*
- Motor Phase: *The coils responsible for rotating the motor to a certain angle*