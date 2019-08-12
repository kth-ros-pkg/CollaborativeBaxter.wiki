# Introduction
This package is based on the `object-recognition` package (see the References part). It allows to detect the box on the table and its pose, thanks to OpenCV, grasp it, and then present it to the operator. The inspection part is then realized by a OpenCV Hough circle detection.

# How-to...

## Launch the node

Open a terminal, and execute the following command: 
- For assembly task: `roslaunch assembly_task assembly_task.launch`
- For inspection task: `roslaunch inspection_task inspection_task.launch`

# References

- `object-recognition` project from apollack11 : https://github.com/apollack11/object-recognition
- The conference paper on which the demo has been based can be found [here](https://www.researchgate.net/profile/Ilias_El_Makrini/publication/321817014_Design_of_a_collaborative_architecture_for_human-robot_assembly_tasks/links/5a4bade6aca2729b7c893bfb/Design-of-a-collaborative-architecture-for-human-robot-assembly-tasks.pdf?_sg%5B0%5D=I35Jj3qMfaWhcwOLpkw8_ZnxSgihfXEsyJNuVlfgAbhqTiTyKatIuGI6U1IyG1GgkqFH6uUF4C5Z0vQrTRbI2w.Xpfv-IIQklWuVoGV9p5uRSnI-tebvVqQzwqVp2r-LdLEG3dSnr4vUV6gFU37Ht7_3MisGCbDFDiP0ct8zobq8w&_sg%5B1%5D=rN-euCe3EJTPwwC0P3tbdOS4NBtzxarCugvLIzh5XjoXv1CiXcgVsAJncISGbUDMpg5K8eVx27nW3JAEqMW-g-NIvL5_80r5_Eucwttby9Gb.Xpfv-IIQklWuVoGV9p5uRSnI-tebvVqQzwqVp2r-LdLEG3dSnr4vUV6gFU37Ht7_3MisGCbDFDiP0ct8zobq8w&_iepl=) 