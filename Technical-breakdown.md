# Technical breakdown

Now breaking the problem based on the technical details:

The problem consists of these parts:
0. Creating the image
- Taking a photo using camera
- Cropping it into desired format
- Converting it into machine readable format

1. Data transfer mechanism 
- At the beginning, transfer the machine readable format of image to SoC
- At the end, transfer the machine readable format of image to outside

2. Processing the image data
- Storing the image data in memory
- Performing calculations to convert into desired format
- Storing the processed data back to memory
- Ensuring the output specifications are met

