<div class="header" role="banner">

<img src="pics/UAlberta_Icon.png" class="logo"
alt="University of Alberta" />

<div class="wrap">

## [Faculty of Science](https://science.ualberta.ca/)

# [Department of Computing Science](https://www.ualberta.ca/computing-science)

</div>

</div>

# Abhineet Singh

|  |  |
|:--:|:--:|
|  | <img src="pics/email_addr.jpg" class="demoimg" width="512" /> <img src="pics/self_20190929_150806.jpg" class="demoimg" width="1024" /> |

I am a postdoctoral researcher working with
<a href="https://webdocs.cs.ualberta.ca/~nray1/" target="blank">Prof.
Nilanjan Ray</a> at the
<a href="https://ualbertavisual.ca" target="blank">UAlberta VISUAL
lab</a> and <a
href="https://albertacancer.ca/leap-magazine/dr-gilbert-bigras-true-calling-pathologist/"
target="blank">Dr. Gilbert Bigras</a> at the [Cross Cancer
Institute](https://www.albertahealthservices.ca/cci/cci.aspx). We are
looking into ways to improve biomarker detection in digital pathology
images with interpretable deep learning, which would assist pathologists
in performing better cancer diagnoses and prognoses.\
\
Prof. Ray also supervised my [PhD
work](https://github.com/abhineet123/p2s-video/blob/master/docs/p2s_vid_phd_thesis.pdf),
which was mostly about [object detection and segmentation with language
modeling](https://webdocs.cs.ualberta.ca/~asingh1/p2s), though I also
spent several years working on [multi-object
tracking](https://github.com/abhineet123/deep_mdp), [cell detection in
time-lapse microscopy
images](https://github.com/abhineet123/ipsc_prediction), and [river ice
segmentation](https://github.com/abhineet123/river_ice_segmentation).\
\
Alongside my doctoral research, I spent several years in the industry,
learning to apply computer vision to solve a wide range of real-world
problems. I was with [Mojow Autonomous Solutions](https://www.mojow.ai/)
for over two years, researching ways to [automate farming
operations](https://www.mojow.ai/ai-ml), including rock detection,
implement folding, and autonomous navigation in a self-driving tractor.
I spent another year at <a
href="https://www.calgaryinnovationcoalition.ca/members/alberta-center-for-advanced-mnt-products-(acamp)"
target="blank">ACAMP</a>, working on [human and animal
detection](https://github.com/abhineet123/animal_detection), and
chain-link fence damage detection for an [autonomous security
ATV](https://www.youtube.com/watch?v=vpKs264G6O4). I also did a 6-month
internship at [ISL Adapt](https://isladapt.com/), where I worked on
[vehicle and pedestrian
tracking](https://github.com/abhineet123/deep_mdp) for road traffic
analysis to improve the design of intersections and roundabouts.\
\
Prior to that, I was with the [Vision & Robotics
group](https://webdocs.cs.ualberta.ca/~vis/research.htm) at the
University of Alberta, where I completed my MSc under [Prof. Martin
Jagersand](https://webdocs.cs.ualberta.ca/~jag/). My [master's
thesis](https://github.com/abhineet123/MTF/blob/master/Docs/mtf_thesis.pdf)
was about [high precision 2D tracking in natural
images](https://webdocs.cs.ualberta.ca/~vis/mtf/) and its application to
[uncalibrated visual
servoing](https://webdocs.cs.ualberta.ca/~vis/trackDB/).\
\
I completed my undergraduation from [IIIT
Allahabad](https://www.iiita.ac.in/) with a major in computer vision.
While there, I worked with [Prof. Anupam
Agrawal](https://it.iiita.ac.in/?pg=facultypage&uid=anupam) on several
vision projects, including my <a
href="https://github.com/abhineet123/abandoned_object_detection/blob/master/docs/thesis.pdf"
target="blank">B.Tech thesis</a> on [abandoned object
detection](https://github.com/abhineet123/abandoned_object_detection)
and a <a
href="https://github.com/abhineet123/hyperspectral_classification/blob/master/docs/hyperspectral_classification_report.pdf"
target="blank">term project</a> on [hyperspectral image
analysis](https://github.com/abhineet123/hyperspectral_classification).\
I also spent two summers working with [Prof. Madasu
Hanmandlu](https://ctech.iitd.ac.in/hanmandlu.html) at [IIT
Delhi](https://www.iitd.ac.in/), applying classical machine learning
techniques like support vector machines and fuzzy logic for
<a href="https://github.com/abhineet123/online_signature_verification"
target="blank">online signature verification</a>.\
\
My research interests include all aspects of computer vision and machine
learning, though I am particularly interested in the application of deep
learning for visual recognition tasks like [object detection,
segmentation and
tracking](https://github.com/abhineet123/Deep-Learning-for-Tracking-and-Detection).

------------------------------------------------------------------------

# Projects

- **Nucleus segmentation and classification in histopathology images**:
  (Jan 2026 - Present): Supervisors: [Gilbert
  Bigras](https://albertacancer.ca/leap-magazine/dr-gilbert-bigras-true-calling-pathologist/),
  Cross Cancer Institute, [Nilanjan
  Ray](https://webdocs.cs.ualberta.ca/~nray1/), University of Alberta
  - Adapting [QuPath](https://qupath.github.io/),
    [CVAT](https://www.cvat.ai/), and
    [FiftyOne](https://voxel51.com/fiftyone) to work together for
    efficient interactive semi-automated annotation of histopathology
    images with pathologist-in-the-loop
  - Integrating 4 SOTA models for auto-annotation:
    [Cellpose](https://github.com/mouseland/cellpose),
    [CellViT++](https://github.com/tio-ikim/cellvit-plus-plus),
    [InstanSeg](https://github.com/instanseg/instanseg),
    [StarDist](https://github.com/stardist/stardist)

  \
- [**Video Detection and Segmentation with Language
  Modeling**](https://webdocs.cs.ualberta.ca/~asingh1/p2s): (Nov 2023 -
  Present): Supervisor:
  <a href="https://webdocs.cs.ualberta.ca/~nray1/" target="blank">Nilanjan
  Ray</a>, University of Alberta
  - Adapting the [Pix2Seq
    framework](https://github.com/google-research/pix2seq) for video
    object detection
  - Extending it for autoregressive panoptic segmentation in both images
    and videos
  - \[<a
    href="https://ualberta.scholaris.ca/items/55b1cccb-d18f-4f9f-b6ef-0abe2a4e2681"
    target="blank">thesis</a>\] \[[video detection
    paper](https://ieeexplore.ieee.org/document/11115031)\]
    \[[segmentation paper](https://arxiv.org/abs/2602.21627)\]
    \[[code](https://github.com/abhineet123/p2s-video)\] \[[data and
    models](https://huggingface.co/abhineet123/p2s-video)\]

  \
- **End-to-End Multi-Object Tracking with Sequence Prediction**: (July
  2020 - Oct 2023): Supervisor: [Nilanjan
  Ray](https://webdocs.cs.ualberta.ca/~nray1/), University of Alberta
  - Adapting a couple of dense video captioning methods for multi-object
    tracking
  - Creating a language of trajectories so that a sentence corresponds
    to a trajectory and a multi-sentence caption corresponds to the set
    of all trajectories in the video clip
  - \[<a
    href="https://github.com/abhineet123/deep_mdp/blob/master/docs/e2e_mot_candidacy.pdf"
    target="blank">candidacy proposal</a>\]

  \
- <a
  href="https://www.ualberta.ca/folio/2021/04/research-targets-faster-safer-source-of-islet-cells-for-people-with-type-1-diabetes.html"
  target="blank"><strong>Automated Analysis of Inducible Pluripotent Stem
  Cell (iPSC) development</strong></a>: (May 2021 - March 2023):
  Supervisors: [Nilanjan Ray](https://webdocs.cs.ualberta.ca/~nray1/),
  University of Alberta, <a
  href="https://www.linkedin.com/in/drnidheeshdadheech/?originalSubdomain=ca"
  target="blank">Nidheesh Dadheech</a>, University of Alberta
  - Determine the viability of iPSCs in early stages of growth by
    analyzing time-lapse microscopy images of cell cultures
  - Adapted 3 video and 3 static instance segmentation methods to solve
    this problem
  - \[[paper](https://www.melba-journal.org/papers/2023:014.html)\]
    \[[arxiv](https://arxiv.org/abs/2305.14575)\] \[<a
    href="https://github.com/abhineet123/ipsc_prediction/blob/master/docs/ipsc_paper.pdf"
    target="blank">pdf</a>\] \[<a
    href="https://github.com/abhineet123/ipsc_prediction/blob/master/docs/ipsc_supplementary.pdf"
    target="blank">supplementary</a>\]
    \[[code](https://github.com/abhineet123/ipsc_prediction)\] \[[data
    and models](https://huggingface.co/abhineet123/ipsc_prediction)\]

  \
- **Deep MDP**: (May 2019 - April 2021): Supervisor:
  <a href="https://webdocs.cs.ualberta.ca/~nray1/" target="blank">Nilanjan
  Ray</a>, University of Alberta
  - Attempted to improve the performance of the MDP system and remove
    its heavy dependency on handcrafted features and heuristics by
    incorporating deep learning
  - Created an elegant abstraction to generalize the MDP framework to
    incorporate deep learning-based trackers, feature extractors and
    classifiers
  - Added support for cell tracking in microscopy images
  - Created a [parameter specification and parsing
    library](https://pypi.org/project/paramparse/) to handle deeply
    nested and modular systems
  - \[[paper](https://arxiv.org/abs/2310.14294)\] \[<a
    href="https://github.com/abhineet123/deep_mdp/blob/master/docs/e2e_mot_candidacy.pdf"
    target="blank">candidacy proposal</a>\]
    \[[code](https://github.com/abhineet123/deep_mdp)\]

  \
- **Fence Damage Detection with Laser Imaging**: (September 2020 - March
  2021): Supervisor: [Ken
  Brizel](https://www.linkedin.com/in/ken-brizel-04219a46/), ACAMP
  - Developed and analysed algorithms to detect small holes in fences
    using laser line detection based fence mask extraction and computer
    vision based hole detection

  \
- **Animal and Human Detection with Deep Learning** : (May-August 2018,
  January-April 2019): Supervisors: [Nilanjan
  Ray](https://webdocs.cs.ualberta.ca/~nray1/), University of Alberta,
  [Nehla
  Ghouaiel](https://www.linkedin.com/in/nehla-ghouaiel-99475132/?locale=en_US),
  ACAMP
  - Trained and tested 6 deep CNN based object detectors - RFCN, SSD,
    YOLO(1,2,3) and 3 variants of Faster RCNN - Inceptionv4, ResNet101,
    NAS - for detecting humans and 8 different types of animals
  - Trained and tested several instance segmentation methods like Mask
    RCNN and Sharpmask to generate realistic augmented data
  - Used Tensorflow, Darknet and Pytorch for implementation.
  - Created a ROS compatible application ready for deployment on an
    autonomous ATV.
  - Developed efficient ways to get compressed video data from the ATV
    to the GPU server.
  - Helped develop a fence damage detection algorithm using laser based
    line detection and unsupervised learning.
  - \[[paper](https://ieeexplore.ieee.org/document/9093504)\] \[<a
    href="https://github.com/abhineet123/animal_detection/blob/master/docs/animal_detection.pdf"
    target="blank">pdf</a>\] \[<a
    href="https://github.com/abhineet123/animal_detection/blob/master/docs/animal_detection_supp.pdf"
    target="blank">supplementary</a>\]
    \[[code](https://github.com/abhineet123/animal_detection)\]
    \[[data](https://huggingface.co/datasets/abhineet123/animal_detection)\]
    \[[labeling tool demo](https://youtu.be/ZkjcP8s0QVQ)\] \[[atv
    video](https://youtu.be/vpKs264G6O4)\]

  \
- **River Ice Segmentation with Deep Learning** : (Jan 2018-May 2019):
  Supervisor: [Nilanjan Ray](https://webdocs.cs.ualberta.ca/~nray1/) and
  [Mark Loewen](https://apps.ualberta.ca/directory/person/mrloewen),
  University of Alberta
  - Adapted 4 state of the art deep architectures - UNet, SegNet,
    Deeplab and DenseNet - for dense pixelwise segmentation of river ice
    images
  - Used Keras, Theano and Tensorflow for implementation.
  - \[[paper](https://ieeexplore.ieee.org/document/9063496)\] \[<a
    href="https://ieee-dataport.org/open-access/alberta-river-ice-segmentation-dataset"
    target="blank">dataset</a>\]
    \[[arxiv](https://arxiv.org/abs/1901.04412)\] \[<a
    href="https://github.com/abhineet123/river_ice_segmentation/blob/master/docs/river_ice_segm_paper.pdf"
    target="blank">pdf</a>\] \[<a
    href="https://github.com/abhineet123/river_ice_segmentation/blob/master/docs/river_ice_segm_supp.pdf"
    target="blank">supplementary</a>\] \[<a
    href="https://github.com/abhineet123/river_ice_segmentation/blob/master/docs/river_ice_seg_cmput617.pdf"
    target="blank">report</a>\] \[<a
    href="https://webdocs.cs.ualberta.ca/~vis/asingh1/docs/river_ice_seg_cmput617.zip"
    target="blank">ppt</a>\]
    \[[code](https://github.com/abhineet123/river_ice_segmentation)\]
    \[[data and
    models](https://huggingface.co/abhineet123/river_ice_segmentation)\]

  \
- **Improving model-based RL with Adaptive Rollout using Uncertainty
  Estimation** : (Jan 2018-April 2018): Supervisor: [Martha
  White](https://webdocs.cs.ualberta.ca/~whitem/), University of
  Alberta,
  - Developed an algorithm to improve model based RL by automatically
    selecting the imagination rollout length for planning.
  - Used Pytorch for implementation
  - Adapted Python implementations of several baseline algorithms like
    Deep PILCO and NAF to be compatible with OpenAI Gym.
  - \[<a
    href="https://webdocs.cs.ualberta.ca/~vis/asingh1/docs/adaptive_rollout_cmput659.pdf"
    target="blank">report</a>\] \[<a
    href="https://webdocs.cs.ualberta.ca/~vis/asingh1/docs/adaptive_rollout_cmput659.odp"
    target="blank">ppt</a>\]

  \
- **Vehicle and Pedestrian Tracking for Road Traffic Analysis** : (March
  2017-Jan 2018): Supervisor: [Nilanjan
  Ray](https://webdocs.cs.ualberta.ca/~nray1/), University of Alberta,
  [Douglas
  Hallett](https://www.researchgate.net/profile/Douglas_Hallett), [ISL
  Adapt](https://isladapt.com/)
  - Created a system for tracking vehicles and pedestrians in real time
    traffic videos of roundabouts and intersections captured from UAV
    and pole mounted cameras.
  - Created a highly efficient python implementation of the
    <a href="https://cvgl.stanford.edu/projects/MDP_tracking/"
    target="blank">MDP online multi object tracker</a> using opencv,
    cuda and numpy to obtain a tenfold speed increase over the Matlab
    version and make it suitable for real time deployment.
  - Adapted an open source PyQt based graphical tool to perform
    integrated detection, tracking and semi automated labelling.
  - \[<a
    href="https://github.com/abhineet123/Deep-Learning-for-Tracking-and-Detection"
    target="blank">resources</a>\]

  \
- **Modular Tracking Framework: A Unified Approach to Registration based
  Tracking** : (Jan 2015-Feb 2017): Supervisor: [Martin
  Jagersand](https://webdocs.cs.ualberta.ca/~jag/), University of
  Alberta
  - Devised a novel way to study registration based trackers by
    decomposing them into three constituent sub modules: appearance
    model, search method and state space model
  - Empirically tested different combinations of sub modules to produce
    novel and interesting observations and insights missing in each
    method's original paper due to limited testing.
  - Proposed two new appearance models and several new composite search
    methods to achieve a new state of the art in registration tracking.
  - Conducted experiments using four large datasets:
    <a href="https://webdocs.cs.ualberta.ca/~vis/trackDB/"
    target="blank">TMT</a>,
    <a href="https://ilab.cs.ucsb.edu/tracking_dataset_ijcv/"
    target="blank">UCSB</a>, <a
    href="https://cmp.felk.cvut.cz/cmp/demos/Tracking/linTrack//data/index.html"
    target="blank">LinTrack</a> and
    [PAMI](https://cv.snu.ac.kr/jhkwon/PAMI14_tracking/index.htm) - with
    over 100,000 frames in all to ensure their statistical significance.
  - Created an open source tracking framework that can be used to
    reproduce all results and, owing to its efficient C++
    implementation, also address practical tracking requirements.
  - \[[msc
    thesis](https://github.com/abhineet123/MTF/blob/master/Docs/mtf_thesis.pdf)\]
    \[<a
    href="https://github.com/abhineet123/MTF/blob/master/Docs/mtf_results_crv16.pdf"
    target="blank">results paper 1</a>\] \[<a
    href="https://github.com/abhineet123/MTF/blob/master/Docs/ssim_wacv17.pdf"
    target="blank">results paper 2</a>\] \[[results paper
    3](https://github.com/abhineet123/MTF/blob/master/Docs/rsst_crv17.pdf)\]
    \[[systems
    paper](https://github.com/abhineet123/MTF/blob/master/Docs/mtf_iros17.pdf)\]
    \[[website](https://webdocs.cs.ualberta.ca/~vis/mtf/)\]
    \[[video](https://www.youtube.com/embed/WzXhCCCcbTQ?&vq=hd720)\]
    \[[code](https://github.com/abhineet123/MTF)\]

  \
- **Using Deep Learning techniques for 3D Object Recognition** : (Jan
  2014-April 2014): Supervisor: [Dale
  Schuurmans](https://ai.google/research/people/DaleSchuurmans),
  University of Alberta
  - Developed and tested several variants of the 6 hidden layer LeNet-5
    architecture for classification of handwritten digits and 3D real
    world objects represented by the MNIST and NORB datasets
    respectively.
  - Used Matlab deep learning toolbox for implementation.
  - \[<a
    href="https://webdocs.cs.ualberta.ca/~vis/asingh1/docs/3d_object_recog_cmput656.pdf"
    target="blank">report</a>\]

  \
- **Abandoned Object Detection in Video** : (Jan 2013-July 2013):
  Supervisor: [Anupam
  Agrawal](https://it.iiita.ac.in/?pg=facultypage&uid=anupam), IIIT
  Allahabad
  - Implemented a complete modular framework for detecting abandoned and
    removed objects in video streams
  - Written in C++ using OpenCV library and designed to allow new
    methods to be added for any stage of the system with minimum
    programming effort.
  - Tested on 3 public and one custom-made benchmark datasets and was
    found to perform comparably to other contemporary systems
  - \[[paper](https://ieeexplore.ieee.org/document/6725905)\] \[<a
    href="https://github.com/abhineet123/abandoned_object_detection/blob/master/docs/paper.pdf"
    target="blank">pdf</a>\] \[<a
    href="https://github.com/abhineet123/abandoned_object_detection/blob/master/docs/thesis.pdf"
    target="blank">btech thesis</a>\]
    \[[code](https://github.com/abhineet123/abandoned_object_detection)\]
    \[<a
    href="https://github.com/abhineet123/abandoned_object_detection/blob/master/docs/programming_guide.pdf"
    target="blank">programming guide</a>\] \[<a
    href="https://github.com/abhineet123/abandoned_object_detection/blob/master/docs/user_guide.pdf"
    target="blank">user guide</a>\]

  \
- **Multi Object Recognition in an Indoor Environment** : (July 2012-Nov
  2012): Supervisor: [U.S.
  Tiwary](https://www.researchgate.net/profile/Uma_Shanker_Tiwary), IIIT
  Allahabad
  - Implemented an object recognition system based on a hierarchical
    model of visual processing in the human visual cortex
  - System learns both invariance to object transformations and
    selectivity towards specific object features in an incremental
    manner, across several layers
  - Matlab was used for implementation and a custom created database of
    several common indoor objects was used for testing the system
  - \[<a
    href="https://webdocs.cs.ualberta.ca/~vis/asingh1/docs/Mult_Object_Recognition_Report.pdf"
    target="blank">report</a>\]

  \
- **Online signature verification using segment level fuzzy modelling**
  : (May 2011/12 - June 2011/12): Supervisor: [Madasu
  Hanmandlu](https://ee.iitd.ernet.in/people/mhanumandlu.html), IIT
  Delhi
  - Signature was segmented on the basis of geometric extrema and
    segments of different samples were matched using dynamic time
    warping
  - Matching segments were compared using Mamdani fuzzy model
  - Very high accuracies of over 97% were obtained in both recognition
    and verification steps
  - \[<a
    href="https://ietresearch.onlinelibrary.wiley.com/doi/10.1049/iet-bmt.2012.0048"
    target="blank">paper</a>\] \[<a
    href="https://github.com/abhineet123/online_signature_verification/blob/master/docs/online_signature_verification_iet_biometrics14.pdf"
    target="blank">pdf</a>\]
    \[[code](https://github.com/abhineet123/online_signature_verification)\]

  \
- **Dimensionality reduction and classification of hyper spectral remote
  sensing images** : (Jan 2012 - May 2012): Supervisor: [Anupam
  Agrawal](https://it.iiita.ac.in/?pg=facultypage&uid=anupam), IIIT
  Allahabad
  - Dimensionality reduction was carried out using both PCA and ICA
    techniques. The latter was implemented using FastICA algorithm
  - Classification was done using Support Vector Machine with sequential
    minimal optimization algorithm
  - The system was tested on both 224 band
    <a href="https://aviris.jpl.nasa.gov/" target="blank">AVIRIS</a> and
    210 band <a
    href="https://proceedings.spiedigitallibrary.org/proceeding.aspx?articleid=1008895"
    target="blank">HYDICE</a> images
  - \[[paper](https://www.proquest.com/docview/1464741308)\] \[<a
    href="https://github.com/abhineet123/hyperspectral_classification/blob/master/docs/hyperspectral_classification_paper_ijcar13.pdf"
    target="blank">pdf</a>\]
    \[[code](https://github.com/abhineet123/hyperspectral_classification)\]

  \
- **Object Based Change Detection in Multi Temporal High Resolution
  Satellite Images** : (July 2011-Nov 2011): Supervisor: [Anupam
  Agrawal](https://it.iiita.ac.in/?pg=facultypage&uid=anupam), IIIT
  Allahabad
  - Analyzed, debugged and documented an existing work based on multi
    feature fusion based change detection and also extended it with a
    hierarchical clustering based approach
  - The results of these were compared with each other as well as with
    existing pixel based methods
  - The system was tested on Google Earth images of IIIT-A taken in 2004
    and 2008 and was found to give high accuracies of over 95% with both
    methodologies

  \

\

------------------------------------------------------------------------

# Publications

- [Tokenizing Semantic Segmentation with Run Length
  Encoding](https://arxiv.org/abs/2602.21627) \[arXiv\] \[Feb 2026\]
  [\[pdf\]](https://github.com/abhineet123/p2s-video/blob/master/docs/p2s_vid_sem_seg_paper.pdf)
  [\[code\]](https://github.com/abhineet123/p2s-video)
  [\[models\]](https://huggingface.co/abhineet123/p2s-video)
  [\[web\]](https://webdocs.cs.ualberta.ca/~asingh1/p2s/)
- [Improving Token-Based Object Detection With
  Video](https://ieeexplore.ieee.org/document/11115031) \[IEEE Access\]
  \[Aug 2025\]
  [\[pdf\]](%20https://github.com/abhineet123/p2s-video/blob/master/docs/p2s_vid_det_paper.pdf)
  [\[code\]](https://github.com/abhineet123/p2s-video)
  [\[models\]](https://huggingface.co/abhineet123/p2s-video)
  [\[web\]](https://webdocs.cs.ualberta.ca/~asingh1/p2s/)
- [Scale up manufacturing approach for production of human induced
  pluripotent stem cell-derived islets using Vertical Wheel
  bioreactors](https://www.nature.com/articles/s41536-025-00409-y) \[npj
  Regenerative Medicine\] \[May 2025\]
- [Towards Early Prediction of Human iPSC Reprogramming
  Success](https://www.melba-journal.org/papers/2023:014.html) \[MELBA\]
  \[Nov 2023\] \[also accepted in MIDL 2024\]
  [\[pdf\]](%20https://github.com/abhineet123/ipsc_prediction/blob/master/docs/ipsc_paper.pdf)
  [\[supplementary\]](https://github.com/abhineet123/ipsc_prediction/blob/master/docs/ipsc_supplementary.pdf)
  [\[code\]](https://github.com/abhineet123/ipsc_prediction) [\[data and
  models\]](https://huggingface.co/abhineet123/ipsc_prediction)
- [Deep MDP: A Modular Framework for Multi-Object
  Tracking](https://arxiv.org/abs/2310.14294) \[arXiv\] \[Oct 2023\]
  [\[code\]](https://github.com/abhineet123/deep_mdp)
  [\[dataset\]](https://huggingface.co/datasets/abhineet123/ua_detrac)
- [To filter prune, or to layer prune, that is the
  question](https://link.springer.com/chapter/10.1007/978-3-030-69535-4_45)
  \[ACCV\] \[Dec 2020\]
  [\[pdf\]](https://webdocs.cs.ualberta.ca/~vis/asingh1/docs/ACCV20_To_filter_prune_or_to_layer_prune_that_is_the_question_camera_ready.pdf)
- [One-Shot Layer-Wise Accuracy Approximation for Layer
  Pruning](https://ieeexplore.ieee.org/document/9191238) \[ICIP\] \[Oct
  2020\]
  [\[pdf\]](https://webdocs.cs.ualberta.ca/~vis/asingh1/docs/ICIP20_One_Shot_Layer_Wise_Accuracy_Approximation_for_Layer_Pruning.pdf)
- [Animal Detection in Man-made
  Environments](https://ieeexplore.ieee.org/document/9093504) \[WACV\]
  \[Mar 2020\]
  [\[pdf\]](https://github.com/abhineet123/animal_detection/blob/master/docs/animal_detection.pdf)
  [\[supplementary\]](https://github.com/abhineet123/animal_detection/blob/master/docs/animal_detection_supp.pdf)
  [\[demo\]](https://youtu.be/ZkjcP8s0QVQ)
  \[[spotlight](https://youtu.be/WBSNOEsNLf4)\]
  [\[poster\]](https://github.com/abhineet123/animal_detection/blob/master/docs/animal_detection_poster.pdf)
  [\[code\]](https://github.com/abhineet123/animal_detection)
  [\[dataset\]](https://huggingface.co/datasets/abhineet123/animal_detection)
- [River Ice Segmentation with Deep
  Learning](https://ieeexplore.ieee.org/document/9063496) \[TGRS\] \[Feb
  2020\]
  [\[pdf\]](https://github.com/abhineet123/river_ice_segmentation/blob/master/docs/river_ice_segm_paper.pdf)
  [\[supplementary\]](https://github.com/abhineet123/river_ice_segmentation/blob/master/docs/river_ice_segm_supp.pdf)
  [\[report\]](https://github.com/abhineet123/river_ice_segmentation/blob/master/docs/river_ice_seg_cmput617.pdf)
  [\[code\]](https://github.com/abhineet123/river_ice_segmentation)
  [\[results\]](https://huggingface.co/abhineet123/river_ice_segmentation)
- [Modular Tracking Framework: A Fast Library for High Precision
  Tracking](https://ieeexplore.ieee.org/document/8206227) \[IROS\] \[Sep
  2017\]
  [\[pdf\]](https://github.com/abhineet123/MTF/blob/master/Docs/mtf_iros17.pdf)
  [\[video\]](https://youtu.be/WzXhCCCcbTQ)
  [\[code\]](https://github.com/abhineet123/MTF)
  [\[web\]](https://webdocs.cs.ualberta.ca/~vis/mtf/)
- [Real-Time Salient Closed Boundary Tracking via Line Segments
  Perceptual Grouping](https://ieeexplore.ieee.org/document/8206291)
  \[IROS\] \[Sep 2017\]
  [\[pdf\]](https://webdocs.cs.ualberta.ca/~asingh1/mtf/boundary_detection_tracking_iros17.pdf)
  [\[video\]](https://webdocs.cs.ualberta.ca/~asingh1/mtf/boundary_detection_tracking_iros17.mp4)
  [\[code\]](https://github.com/NathanUA/SalientClosedBoundaryTracking)
- [4-DoF Tracking for Robot Fine Manipulation
  Tasks](https://ieeexplore.ieee.org/document/8287712) \[CRV\] \[May
  2017\]
  [\[pdf\]](https://github.com/abhineet123/MTF/blob/master/Docs/rsst_crv17.pdf)
- [Unifying Registration based Tracking: A Case Study with Structural
  Similarity](https://ieeexplore.ieee.org/document/7926602) \[WACV\]
  \[Mar 2017\]
  [\[pdf\]](https://github.com/abhineet123/MTF/blob/master/Docs/ssim_wacv17.pdf)
  [\[supplementary\]](https://github.com/abhineet123/MTF/blob/master/Docs/ssim_wacv17_supplementary.pdf)
- [Modular Decomposition and Analysis of Registration based
  Trackers](https://ieeexplore.ieee.org/document/7801507) \[CRV\] \[Jun
  2016\]
  [\[pdf\]](https://github.com/abhineet123/MTF/blob/master/Docs/mtf_results_crv16.pdf)
  [\[ppt\]](https://webdocs.cs.ualberta.ca/~asingh1/mtf/mtf_results_crv16.pptx)
- [RKLT: 8 DOF Real-Time Robust Video Tracking Combing Coarse Ransac
  Features and Accurate Fast Template
  Registration](https://ieeexplore.ieee.org/document/7158323) \[CRV\]
  \[Jun 2015\]
  [\[pdf\]](https://github.com/abhineet123/MTF/blob/master/Docs/rklt_crv15.pdf)
  [\[code\]](https://github.com/abhineet123/PTF)
- [Online signature verification using segment-level fuzzy
  modelling](https://ietresearch.onlinelibrary.wiley.com/doi/10.1049/iet-bmt.2012.0048)
  \[IET Biometrics\] \[Sep 2014\]
  [\[pdf\]](https://github.com/abhineet123/online_signature_verification/blob/master/docs/online_signature_verification_iet_biometrics14.pdf)
  [\[code\]](https://github.com/abhineet123/online_signature_verification)
- [An interactive framework for abandoned and removed object detection
  in video](https://ieeexplore.ieee.org/document/6725905) \[INDICON\]
  \[Dec 2013\]
  [\[pdf\]](https://github.com/abhineet123/abandoned_object_detection/blob/master/docs/paper.pdf)
  [\[code\]](https://github.com/abhineet123/abandoned_object_detection)
- [An Assessment of the Impact of Dimensionality Reduction on the Speed
  and Accuracy of Hyperspectral Image
  Classification](https://www.proquest.com/docview/1464741308?sourcetype=Scholarly%20Journals)
  \[IJACR\] \[Sep 2013\]
  [\[pdf\]](https://github.com/abhineet123/hyperspectral_classification/blob/master/docs/hyperspectral_classification_paper_ijcar13.pdf)
  [\[report\]](https://github.com/abhineet123/hyperspectral_classification/blob/master/docs/hyperspectral_classification_report.pdf)
  [\[code\]](https://github.com/abhineet123/hyperspectral_classification)

# Teaching

- **CMPUT 175: Introduction to the Foundations of Computation**, Fall
  2013, [Mohammad R.
  Salavatipour](https://webdocs.cs.ualberta.ca/~mreza/)
  - conducted weekly labs and graded two assignments
- **CMPUT 206: Digital Image Processing**, Winter 2014, [Anup
  Basu](https://webdocs.cs.ualberta.ca/~anup/)
  - graded two assignments and gave tutorials on Photoshop, 3DS Max and
    OpenCV
- **CMPUT 399: Visual Recognition**, Fall 2014, [Nilanjan
  Ray](https://webdocs.cs.ualberta.ca/~nray1/)
  - graded four assignments and designed a new assignment on object
    recognition using deep CNNs
- **CMPUT 411: Introduction to Computer Graphics**, Fall 2015, 2018
  [Herb Yang](https://webdocs.cs.ualberta.ca/~yang/)
  - conducted weekly labs and graded two assignments
- **CMPUT 411: Introduction to Computer Graphics**, Fall 2016, 2017,
  [Dale Schuurmans](https://webdocs.cs.ualberta.ca/~dale/)
  - conducted weekly labs and graded four assignments
- **CMPUT 428: Computer Vision**, Winter 2018, [Martin
  Jagersand](https://webdocs.cs.ualberta.ca/~jag/)
  - conducted weekly labs and graded seven assignments
- **CMPUT 174: Introduction to the Foundations of Computation**, Fall
  2021, [Martin Müller](https://webdocs.cs.ualberta.ca/~mmueller/)
  - conducted weekly labs and graded two assignments
- **CMPUT 206: Digital Image Processing**, Winter 2015, 2017, 2020,
  2021, 2023, 2024 [Nilanjan
  Ray](https://webdocs.cs.ualberta.ca/~nray1/)
  - conducted weekly labs and designed and graded assignments
- **CMPUT 328: Visual Recognition**, Fall 2019, 2020, 2022, 2023, 2024
  [Nilanjan Ray](https://webdocs.cs.ualberta.ca/~nray1/)
  - conducted weekly labs, and designed and graded assignments
- **CMPUT 411: Introduction to Computer Graphics**, Winter 2025, [Mark
  Fiala](https://www.linkedin.com/in/fialamark/)
  - conducted weekly labs and graded ten assignments

\

\

<div class="statcounter">

<a href="https://statcounter.com/" target="_blank"
title="web counter"><img
src="https://c.statcounter.com/10689167/0/13238b98/0/"
class="statcounter" alt="web counter" /></a>

</div>
