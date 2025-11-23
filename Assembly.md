Assembly of DIY Sim Racing Loadcell, this takes into account you have already heat pressed all inserts as stated in the Heat Press notes.

![PXL_20251115_195357278](https://github.com/user-attachments/assets/37cbfc24-7ed6-488b-bc1b-0785bad5ec00)

After printing all parts its time to assemble the load cell, this a relatively simple assembly and should take no longer than 15 minutes 

* First thing is to press to the bearings in, this assembly uses a total of 6000ZZ bearings, start by pressing the bearings into the base module, i did this by using the furniture bolts to pull the bearings into place. 

* Next press the bearings into the "Loadcell Bearing" part, this can be done in a vice or with a hammer. 

* Once all bearings are pressed mount the USB Bulkhead connector as this will be hard to access later on, you can see it mounts towards the front of base and uses 2 x 2.5mm x 6mm screws (The length of these screws doesnt hugely matter so if you have longer that is fine).

* Once this is done use the smaller Furniture bolts to mount the Shaft Brackets to the main shaft, after this use the larger 10mm furniture bolts to attach the "Loadcell Bearing" component to the main shaft (this will be snug fit so don't worry) 

* Now push the shaft down into the base till the base bearing holes line up with the shaft holes, insert the 10mm furniture bolts and tighten, this only need to be nipped up you don't need to swing on it. 

**Note: The load cell has 4 holes in it, 2 x M5 and 2 x M4, the M4 closest to the end of the load cell needs drilling out to 8mm to let an M6 bolt pass through it at a later point.**

* Once drilled insert the load cell and tighten with 2 x M5 x 16mm cap head screws. The direction doesn't matter as we can account for this in the Arduino code later. 

**This is optional but at this point I decided to make a small box out of PLA which is the design files, I didn't like the idea of the Arduino being able to move inside when the force is applied to the handbrake. The box is simply stuck down with some double sided tape.**

Connect the Arduino to the USB C adapter and place into box then screw cover on with 4 x M2.5 x 6mm screws.

![PXL_20251115_194212816](https://github.com/user-attachments/assets/ba1ec82d-4633-4ef6-8052-726b9cbcae45)

After this its time to fit the springs and bushes as shown below, I settled on a conical bush either side of the spring. This allows for a short throw. To fit the springs slide the M6 x 90mm bolt through the back of the base, through the load cell, bushes, spacers and spring and screw into the M6 threaded insert of the loadcell bearing (Note this is a touch fiddly and you obviously have a spring that could potentially shoot into your eye, proceed at your own risk)

![PXL_20251123_100422835](https://github.com/user-attachments/assets/dc70cfa3-d7c5-4737-868b-2a11cea52187)

Next up insert the "Grip" into the shaft and secure with 2 x M6 x 16mm bolts, you'll notice a channel towards the back of the grip facing away from the user, this was done on purpose as I intend to trim the Grip in Alcantara and this gives me a place to hide the seam, inlcuded in the design files is a cover for this channel which has 1mm either side to allow for material thickness which is secured by 3 x M4 x 8mm countersunk screws. 

![PXL_20251123_150634614](https://github.com/user-attachments/assets/2288b43d-223d-4081-bc91-f42014b05112)
![PXL_20251123_150345329](https://github.com/user-attachments/assets/bc511fd3-e55e-4d24-a0e5-af7b86ce4ac5)


Now simply pop the top cover on and secure with 4 x M3 x 8mm countersunk screws and its assembled. 


