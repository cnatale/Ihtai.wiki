Note: the code in this section is based on the [physics demo/test harness](https://bitbucket.org/chrisnatale/ihtai/src/99f2c2c470705ab0e376ab707c9c31ac0c6a7592/js/physicsdemo.js?at=release_0.011a) that is included in the version 0.011a release branch.

Let's look at a sample instantiation of IHTAI.  

	    var ihtai = new Ihtai({
			clusterCount:10000,
			vectorDim:6,/*number of iostm values + drives*/
			memoryHeight:100,/*how many steps ahead can IHTAI look for an optimal stm trail?*/
			drivesList:drives,
			reflexList:reflexes,
			acceptableRange:9999,/*acceptable range for optimal stm is in square dist*/
			distanceAlgo:"avg" /*avg or endState*/
		});
  
IHTAI instances are passed one object parameter, which contains the following properties:  

* clusterCount: The number of clusters IHTAI will create when presented with unique stimuli before switching over to nearest neighbor approximations.
* vectorDim: The number of input/output stimuli signals, plus drive signals.
* memoryHeight: How many moments ahead can an IHTAI instance look for best known action to take?
* drivesList: An array of drives.
* reflexList: Deprecated. Pass in an empty array.
* acceptableRange: If the best known action to take results in a square distance larger than this value, null will be returned instead
* distanceAlso [optional]: When calculating endState distance, do we use an average of all distances in the memory chain(avg), or only the last one(endState)?


The drivesList parameter requires more explanation. Each individual element in the array is a Drives object, which must implement the following methods/contain the following properties:

* init (Function): Called on initialization of the IHTAI instance. Should handle all instantiation for this drive.
* cycle (Function): Called every time Ihtai.cycle() or Ihtai.daydream() is called. Passed the current stimuli vector and time delta from last cycle. This method implements logic to alter the drive value based on current sensory input. It should return the current drive value.
* undo (Function): Used by daydream(). Revert a Drive's internal properties and targetVal to the state they were in prior to last Drive.cycle() call.
* targetVal (Number): The target value for this drive. IHTAI uses the property when calculating distance from ideal drive values.


Say, for example, we want to give our IHTAI instance a drive that measures tiredness. We could implement something like this:

		var tiredDrive={
			tiredness: 0, prevTiredness:0,
			init: function(){
				return this.tiredness;
			},
			cycle: function(stm,dt){
				this.prevTiredness=this.tiredness;

				if(stm[2] <= 50 || sleepMode){
					if(this.tiredness>0){
						this.tiredness-= 1;
					}
					else
						this.tiredness= 0;
				}
				else{
					if(this.tiredness<100){
						this.tiredness+= 1;
					}
					else{
						this.tiredness=100;
					}
				}

				//clamp vals
				this.tiredness=Math.min(this.tiredness, 100);
				this.tiredness=Math.max(this.tiredness, 0);
				return Math.round(this.tiredness);
			},
			undo: function(){
				this.tiredness=this.prevTiredness;
				return Math.round(this.tiredness);
			},
			targetval: 0
		};
		drives=[tiredDrive];

stm[2] in this case is the movement stimuli signal, which tells us if the IHTAI agent is moving. If yes, it should become more tired this cycle and increase its tiredness value. If no, it should become slightly rested, decreasing its tiredness value.