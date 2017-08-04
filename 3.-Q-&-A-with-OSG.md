
**Q:** What is the turn around time if we wanted to make a pull request for a docker image that had a test for our model?  
**A1:** The turn around time depends on when the image is available and how fast we push them on to our OSG image repo (so called cvmfs repo for images).  Once we push the image to our OSG repo, it takes about 5 -6 hours to propagate to most of the remote worker machines. Add this time with the manual time for you to create the pull request and we do the approval.  
**A2:** If you have the docker hub address we will publish it in our OSG repo and probably they will be available in next two hours.  

**Q:** Are you running a version of Singularity that runs Docker image or do we need to convert our Docker to Singularity?  
**A:** We just need docker image. In fact, we recommend our users to build the image using docker.    

