Welcome to the PythonServer wiki!

## Flask Server Usage

0. Clone the repo: `git clone https://github.com/capstone496/PythonServer.git`
1. Check out the latest master branch: `git checkout master && git pull`. This brings you all the needed scripts and a trained model from which you get a prediction. Install the required python packages by running `pip install -r requirements.txt`. 
2. To run the server based on the Flask microframework, run `python flask_server.py`. No argument is needed. A server is now running from your `localhost:5000`.
3. To invoke the prediction API, use the URL `http://localhost:5000/api/predict`. The name of the prediction API is `api/predict`. You can download [Postman](https://www.getpostman.com) to debug the server. Postman mimics a client and you can use it to `GET` or `POST` the server. When you use Postman to send the upload request (a `POST` in essence):
   1. in the header tab, set your request header to contain `Content-Type` as key `multipart/form-data` as value;
   2. in the body tab, set data type to be `form-data` from the bullet points, string `file` as key with File type, and select an audio file
   3. Click Send.
   For visual illustration see: https://github.com/capstone496/PythonServer/issues/1#issuecomment-471050253 

 