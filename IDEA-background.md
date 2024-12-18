There are two notebooks that currently explore IDEA background:
* `notebook/7_explore_background_particles.ipynb` explores the result of `data_creation/condor_background_IDEA/explore_background_hits_DC.py` which extracts all the background particles R, px, py, pz and generation status.

* `notebook/6_explore_time.ipynb` which explores the output of `data_creation/condor_background_IDEA/explore_time.py` which was used to debug the time of the output hits which resulted in this [issue](https://github.com/key4hep/k4Reco/issues/14)


From these we see that most particles are generated in the drift chamber, the DC has an inner radius of 35cm [[1]](https://indico.cern.ch/event/932973/contributions/4041314/attachments/2139657/3664808/primavera_FCCworkshop_2020.pdf)

![vertexR_IDEA_background](https://github.com/user-attachments/assets/a265f93d-33ef-46d7-8e4b-a08d547177d1)

We also see that the energies of these particles are very small 
![energy_IDEA_background](https://github.com/user-attachments/assets/ee1fc5db-cd17-4901-8a63-9fa3a0b5c674)
This corresponds well to what we observe in the detector visualization
<img width="1113" alt="image(14)" src="https://github.com/user-attachments/assets/efd6f88b-6762-470b-bf05-65a7c6f9fae6" />

All these plots are for 1 event so they need to be reproduced with more data 


