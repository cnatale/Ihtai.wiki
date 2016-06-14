# IHTAI: Integrated Hierarchical-Temporal Artificial Intelligence

## Create Virtual Minds in Your Browser

## What Does it Do?

IHTAI is an unsupervised online machine learning library which facilitates the development of virtual agents that act based on a combination of preprogrammed reflex behaviors, ideal drive states which the agent constantly strives to better reach, and subjective stimuli experience. Learning is a continuous process, allowing for quick adaptation to changes in environment. Instead of supplying an agent with prior data like in most machine learning approaches, an IHTAI agent continually collects its own prior data in a manner similar to a biological organism.

One can think of IHTAI as body-agnostic. For a developer, this means that you program an agent's drives, set ideal values for those drives, and IHTAI will develop emergent behaviors on its own to best reach those drive goals.

**Update(7/20/15)**: I've also started a YouTube channel showcasing experiments performed with IHTAI, available at https://youtu.be/6cpIdHlsQEY?list=PLvKPARrybGuJtQ7nXthuTvhda1FTn_fQF.

## [How Does it Work?](#howdoesitwork)

Take a look at the [Getting Started](https://github.com/cnatale/Ihtai/wiki/Getting-Started) section for code samples. Also visit the [library documentation](http://chrisnatale.info/projects/ihtai/docs_v011a/classes/Ihtai.html). What follows is an explanation of the main theoretical components of IHTAI.

### Clusters

Upon instantiation, an IHTAI agent is given a set number of experience clusters that it can hold. An experience cluster contains a vector that represents a specific combination of Drive and Input/Output Stimuli (DIOS) for a moment in time. As the agent encounters unique combinations of DIOS, clusters are added to its memory. These clusters are accessed quickly through hashing.

Once the agent reaches its maximum allotment of clusters, a k-d tree is built to allow for quick nearest-neighbor searches of available cluster DIOS vectors. From this point on, any DIOS that doesn't directly match an existing cluster instead activates the nearest neighbor cluster. In this way, DIOS combinations can be stored efficiently and accessed quickly.


### The Memorizer

IHTAI's memorizer uses clusters to build a dynamic temporal model that answers the question: "what is the most useful action that an agent should take when presented with a specific DIOS?"

For a unique experience (as represented by a cluster), the memorizer builds a hierarchical temporal list of possible actions, and how close these actions have gotten the agent to its ideal drive state. For example, the agent will know that three cycles from now, its best known behavior in this situation resulted in its drive values being a certain distance from its ideal drive values. Four cycles from now, its best possible action will result in another distance from the ideal drive state, which will also be stored. This continues until the maximum specified memory distance is reached.

The end state with the lowest score (closest to the ideal state) for a particular stimuli combination is selected. The action an agent carried out after its current state on the path to this lowest score DIOS is returned. Thus, an IHTAI agent is able to act in a way that, based on its experience, will most likely lead to the lowest possible drive state. This information is stored in a min-heap keyed on scores, allowing for quick access.

## [Theory](#theory)
IHTAI is an attempt to model artificial intelligence as a continuous process of becoming. IHTAI agents are created with drives that, when combined with sensory input, continually shape and reshape their behaviors over time. An IHTAI agent's nature is inherently fluid and adaptive.