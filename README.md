
the .pt models are not included in the project for now due to big file sizes.

The project tracks:
- cars driving on the road
- the color on the car, using k-means clustering
- an ID is added to the car
- counts of the cars, how many cars are being spotted, and how many have been spotted

the project also creates a coordinate system for the cars.


# how to run
Use python version 3.8.10 or 3.12

Install dependencies from the requirements.txt files. Choose which file depending on your python version.

Use requirements_3_8_remote.txt if a remote server is used.
```
pip install -r requirements.txt
```

Model is not included in the project.
A model can be trained using the notebook.

```
training/car_and_carplate_detection.ipynb
```

The dataset is also gathered from the notebook.
Run all the cells to train the model.
then the best.pt model has to be refrenced in the main.py file at

```
tracker = Tracker('best.pt')
```


then run the file
```
python main.py
```

In the image you can see cars being tracked, along with various info.

To the right is a coordinate system with a bird's-eye view of the motorway.

![bilde](https://github.com/user-attachments/assets/4f7ba484-6355-4b4f-80ec-f2fb206bc29a)








