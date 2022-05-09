Ilastik workflow with MPI images

The image ID 36567 was selected as a reference to make the work comparable.
Different workflows offered by Ilastik were tested to segment the bacteria cells. This is to determine the best workflow for creating the dataset for retraining DeLTA 2.0.A scientific project running parallel is testing other tools.

For each workflow in Ilastik an iterativ approach was followed. Segmentating few cells manually, follow the workflow and try to adjust the parameters, if the result is not satisfying, go back and segment more cells manually.

## Pixel Classification and Object Classification
<img width="961" alt="01_label" src="https://user-images.githubusercontent.com/41990781/167451735-8d4aa9b4-c9dc-46f2-b817-b37b6c97fab8.png">
<img width="961" alt="01_prediction" src="https://user-images.githubusercontent.com/41990781/167451784-7b98465e-8747-4a47-b238-e0b0f213c509.png">
<img width="961" alt="01_thresholding" src="https://user-images.githubusercontent.com/41990781/167451850-b7f2d0c2-4932-4695-a67a-ac72c89d6fb1.png">
<img width="961" alt="02_label" src="https://user-images.githubusercontent.com/41990781/167451889-ada8583a-33c2-4cf0-8d0c-f3f0bb1fb939.png">
<img width="961" alt="02_prediction" src="https://user-images.githubusercontent.com/41990781/167451914-5b59d63f-ceb8-47a1-9a8f-ed659d685435.png">
<img width="961" alt="02_thresholding" src="https://user-images.githubusercontent.com/41990781/167451979-9158030d-9d42-4539-a47d-a260c5658268.png">
<img width="961" alt="03_label" src="https://user-images.githubusercontent.com/41990781/167451997-bb587e91-059a-437b-983c-e467a200a452.png">
<img width="961" alt="03_prediction" src="https://user-images.githubusercontent.com/41990781/167452049-188d38b8-e970-4b3e-b5ee-f5ae53512ec0.png">
<img width="961" alt="03_thresholding" src="https://user-images.githubusercontent.com/41990781/167452079-4a3284c7-77af-4d89-b32e-f8f28e279460.png">

The image was then exported as tiff to see the mask.
![Segmentation](https://user-images.githubusercontent.com/41990781/167455961-02d4af58-06b0-4fd7-afcd-b44fe9f180e1.jpg)


## Pixel Classification
The image was manually labeled until the prediction seemed reasonable.
<img width="961" alt="label" src="https://user-images.githubusercontent.com/41990781/167453014-6c2a91a5-dee7-429f-96de-f2a2c27c9b91.png">

## Autocontext
The image was labeled in two stages.
![1_stage_label](https://user-images.githubusercontent.com/41990781/167454522-3821b9bc-08ae-41c3-9b9d-ae14d14e782f.png)
![2_stage_label](https://user-images.githubusercontent.com/41990781/167454559-d7072399-48ae-459f-87e6-089edbbd20ec.png)

The image was then exported as tiff to see the mask.
![Segmentation](https://user-images.githubusercontent.com/41990781/167454604-69a5eece-a3c7-4fd4-bffd-9b1dc9ad6d5e.jpg)


## Export
For the exports shown above the following settings were used.
![Export_tiff_01](https://user-images.githubusercontent.com/41990781/167456261-f7465f2b-9d0c-4ccf-b2fa-29d6073a79f4.png)



