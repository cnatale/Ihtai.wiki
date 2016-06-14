Let's look at a sample instantiation of IHTAI.  

    var ihtai = new Ihtai({
        clusterCount:500,
        inputClusterDim:5,
        outputClusterDim:2,
        driveClusterDim:1,
        memoryHeight:200,/*how many steps ahead can ihtai look for an optimal stm trail?*/
        drivesList:drives,
        reflexList:[], /*deprecated*/
        acceptableRange:9999,/*acceptable range for optimal stm is in square dist*/
        distanceAlgo:/*'avg'*/ 'endState' /*avg or endState*/,
        candidatePoolSize: 99999999999999999 // should equal memoryHeight * number of output cluster possibilities
    });
  
IHTAI instances are passed one object parameter, which contains the following properties:  

* clusterCount: The number of clusters IHTAI will create when presented with unique stimuli before switching over to nearest neighbor approximations.
* vectorDim: The number of input/output stimuli signals, plus drive signals.
* memoryHeight: How many moments ahead can an IHTAI instance look for best known action to take?
* drivesList: An array of drives.
* reflexList: Deprecated. Pass in an empty array.
* acceptableRange: If the best known action to take results in a square distance larger than this value, null will be returned instead
* distanceAlgo: When calculating endState distance, do we use an average of all distances in the memory chain(avg), or only the last one(endState)?


The drivesList parameter requires more explanation. Each individual element in the array is a Drives object, which must implement the following methods/contain the following properties:

* init (Function): Called on initialization of the IHTAI instance. Should handle all instantiation for this drive.
* cycle (Function): Called every time Ihtai.cycle() or Ihtai.daydream() is called. Passed the current stimuli vector and time delta from last cycle. This method implements logic to alter the drive value based on current sensory input. It should return the current drive value.

Say, for example, we want to give our IHTAI instance a drive that measures nearness to another object. We could implement something like this:

    var nearnessDrive={
        init:function(){
            this.dist=0;
            this.prevDist=0;
        }.bind(this),
        cycle: function(stm,dt){
            this.prevDist = this.dist;
            this.dist = Math.min( roundToNearest( 3, getDist(head, box) ), 998);
            //console.log('cycle dist: ' + this.dist);
            return this.dist;
        }.bind(this),
        undo:function(){         
            this.dist=this.prevDist;
            return this.dist;
        }.bind(this),
        targetval:0 //the goal value
    };