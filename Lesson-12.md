In this lesson, we built a small Flask application to run audio classification of ten different classes of urban noise.

## Preprocessing

First, we downloaded the [UrbanSound8k dataset](https://urbansounddataset.weebly.com/urbansound8k.html), and used librosa to load the .wav files and create a Mel-Frequency Cepstral Cofficient spectrogram (MFCCS) for each. When loading files with librosa, they will automatically be loaded with a sample rate of 22.05KHz, normalized bit depths (between -1 and 1), and a single channel (mono). We use librosa's mfcc function to generate a MFCCS for 40 frequencies, and numpy's pad function to standardize the length of each waveform to 174. Therefore, along with the single channel (mono), each input has the shape: (40, 174, 1). We then used a pandas dataframe, LabelEncoder, and to_categorical to encode the dataset into numpy arrays to be saved and loaded later for training (x_train, x_test, y_train, y_test, yy, le).

```py
import pandas as pd
import numpy as np
import librosa
import os
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import LabelEncoder
from tensorflow.keras.utils import to_categorical

# PREPROCESSING

# extracts and returns MFCC spectrogram
def extract_features(file_name):
    max_pad_len = 174
    try:
        audio, sample_rate = librosa.load(file_name, res_type='kaiser_fast') 
        mfccs = librosa.feature.mfcc(y=audio, sr=sample_rate, n_mfcc=40)
        pad_width = max_pad_len - mfccs.shape[1]
        mfccs = np.pad(mfccs, pad_width=((0, 0), (0, pad_width)), mode='constant')
        print(mfccs.shape)

    except Exception as e:
        print("Error encountered while parsing file: ", file_name)
        return None 
     
    return mfccs

dataset_path = "E:/Documents/CS490/Lesson12/UrbanSound8k/audio/"

metadata = pd.read_csv("E:/Documents/CS490/Lesson12/UrbanSound8k/metadata/UrbanSound8k.csv")

features = []

classes = set()

# extract MFCC spectrogram from all sound files
for ndx, row in metadata.iterrows():
	filename = os.path.join(
		os.path.abspath(dataset_path),
		"fold" + str(row["fold"]),
	    str(row["slice_file_name"])
	    )
	class_label = row["class"]
	classes.add(class_label)
	data = extract_features(filename)
	features.append([data, class_label])

# convert to pandas dataframe
featuresdf = pd.DataFrame(features, columns=['feature', 'class_label'])

print(classes)

X = np.array(featuresdf.feature.tolist())
y = np.array(featuresdf.class_label.tolist())

print(X.shape)
print(y.shape)

le = LabelEncoder()
yy = to_categorical(le.fit_transform(y))

print(yy.shape)

x_train, x_test, y_train, y_test = train_test_split(X, yy, test_size=0.2, random_state=42)

np.save("./preprocessed/x_train.npy", x_train)
np.save("./preprocessed/x_test.npy", x_test)
np.save("./preprocessed/y_train.npy", y_train)
np.save("./preprocessed/y_test.npy", y_test)
np.save("./preprocessed/yy.npy", yy)
np.save("./preprocessed/classes.npy", le.classes_)
```

## Contructing and training the model

```py
import numpy as np
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Dense, Dropout, Activation, Flatten
from tensorflow.keras.layers import Convolution2D, Conv2D, MaxPooling2D, GlobalAveragePooling2D
from tensorflow.keras.optimizers import Adam
from tensorflow.keras.callbacks import ModelCheckpoint
from datetime import datetime
from sklearn import metrics
from sklearn.preprocessing import LabelEncoder

x_train = np.load("./preprocessed/x_train.npy")
y_train = np.load("./preprocessed/y_train.npy")
x_test = np.load("./preprocessed/x_test.npy")
y_test = np.load("./preprocessed/y_test.npy")
yy = np.load("./preprocessed/yy.npy")
le = LabelEncoder()
le.classes_ = np.load("./preprocessed/classes.npy")

# MODEL

num_rows = 40
num_columns = 174
num_channels = 1

x_train = x_train.reshape(x_train.shape[0], num_rows, num_columns, num_channels)
x_test = x_test.reshape(x_test.shape[0], num_rows, num_columns, num_channels)

num_labels = yy.shape[1]
filter_size = 2

def construct_model():
	# Construct model 
	model = Sequential()
	model.add(Conv2D(filters=16, kernel_size=2, input_shape=(num_rows, num_columns, num_channels), activation='relu'))
	model.add(MaxPooling2D(pool_size=2))
	model.add(Dropout(0.2))
	
	model.add(Conv2D(filters=32, kernel_size=2, activation='relu'))
	model.add(MaxPooling2D(pool_size=2))
	model.add(Dropout(0.2))
	
	model.add(Conv2D(filters=64, kernel_size=2, activation='relu'))
	model.add(MaxPooling2D(pool_size=2))
	model.add(Dropout(0.2))
	
	model.add(Conv2D(filters=128, kernel_size=2, activation='relu'))
	model.add(MaxPooling2D(pool_size=2))
	model.add(Dropout(0.2))
	model.add(GlobalAveragePooling2D())
	
	model.add(Dense(num_labels, activation='softmax'))
	
	# Compile the model
	model.compile(loss='categorical_crossentropy', metrics=['accuracy'], optimizer='adam') 
	
	# Display model architecture summary 
	model.summary()

	model.save("./model.h5")

	return model


model = construct_model()

# TRAINING

num_epochs = 72
num_batch_size = 256

checkpointer = ModelCheckpoint(filepath='saved_models/weights.best.basic_cnn.hdf5', 
                               verbose=1, save_best_only=True)
start = datetime.now()

model.fit(x_train, y_train, batch_size=num_batch_size, epochs=num_epochs, validation_data=(x_test, y_test), callbacks=[checkpointer], verbose=1)


duration = datetime.now() - start
print("Training completed in time: ", duration)

# TESTING

# Evaluating the model on the training and testing set
score = model.evaluate(x_train, y_train, verbose=0)
print("Training Accuracy: ", score[1])

score = model.evaluate(x_test, y_test, verbose=0)
print("Testing Accuracy: ", score[1])
```