* Slides on background eval on the vertex https://indico.cern.ch/event/1463349/contributions/6161464/attachments/2949268/5183648/Nate_oct16.pdf

* Explanation on how to generate dataset in [Data generation](https://github.com/doloresgarcia/Tracking_DC/wiki/Data-generation)
* Example plots and plotting explanations in [Datasets CLD background](https://github.com/doloresgarcia/Tracking_DC/wiki/Datasets)
* Link of the model of the CLD overlay: /eos/user/m/mgarciam/EVAL_REPOS/Tracking_CLD/models/281124/
* Evaluation of the background: https://wandb.ai/ml4hep/DC_tracking/runs/m6ntaegq/overview done with 100 files (3000-3100)

The results comparing the CLD with and without background show that the same tracking performance can be achieved (as the one shown in the note without background) 
![Tracking_eff_def1](https://github.com/user-attachments/assets/5d156889-e728-4d86-9b08-daa6acdf8da3)
![tracking_eff_def2](https://github.com/user-attachments/assets/896502ff-7d9d-4fac-9b56-60c70c5cbd17)
with the same percentage of fakes:
* GTTF without background 4.801220813817072
* Conformal tracking without background 5.454859827571815
* GGTF with background 5.372979237855445
* Conformal tracking with background 5.47235911094099