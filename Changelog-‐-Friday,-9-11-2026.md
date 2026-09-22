The following major changes were made to the robot from the start of the school year to Friday, September 11, 2026:

## Building: 
### Intake:
First, we designed an intake on CAD and 3D printed it, then connected smaller hex rods to put small compliance wheels on, but we found that the top set of intake wouldn’t touch the pollen to fully intake the ball. So, we tried using boot wheels that we previously had, but it didn’t fully work because they would jam it into the intake. So, we tried cutting off every other leg to provide an easier entry and prevent jamming. However, they were now not strong enough to push it up resulting in the pollen staying in the middle of the intake.

We then 3D printed a part to help with the intake. The first one we made was too long and too thin (then he broke it) so we optimized it by shrinking it and adding layers. Then we used the previously cut boot wheels on the sides to redirect the pollen into the center of the intake. But the cut boot wheels still had the problem of not fully pushing the pollen. So, we used the original boot wheel without alterations on the sides so that it would hit the side of the pollen rather than the center to redirect the pollen. On the right side of the intake the pollen would get jammed into the drive chain connected to the motor so to prevent this we added one of the cut boot wheels as well as cutting the top off of the boot wheels so that it would more easily redirect the pollen into the center. 

The spacing of everything was still off, so a lot of tweaking was needed to prevent jamming. Along with filing down the corners of the intake that go into the center. Oh also wait go back to the boot wheels. Unfortunately, on the front set of wheels there was space in which the pollen got stuck where the hyper hub was for the two hex rods. To fix this, we repurposed an old green wheel and cut out the center to slide over the hyper hub. To test this jamming issue we had throughout the process, we originally held a motor outside the robot and connected it via hex rods but then mounted it behind the intake with a chain. 

### Control hub and battery mount: 
We 3D printed a battery mount and control hub so that the control hub was more protected and to make the battery more secure and easier to take out when we wanted to. 

### Wires: 
Routed cable from intake motor through middle channel to expansion hub. Rerouted the wheel motor wire to provide more room for intake. Rerouted power switch wire to plastic rather than metal so it wouldn’t short circuit. We printed a servo cable connector cover to make a more secure connection.

## Programming: 
### Will:
He used Claude AI to help generate programming intake motors to make it stutter instead of continuously running to prevent jamming. We changed the timing for how long the intake was off and how long it was on to prevent jamming. At home he worked on an equation to transfer from one pose2D to another. 

### Riley:
He added a class to handle pose2D coordinates. He then adjusted Will’s bezier curve generator so that the points the function outputs to the queue are in the pose2D format.


