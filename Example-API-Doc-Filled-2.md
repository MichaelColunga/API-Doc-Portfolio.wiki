# Retrieve a list of Sound Files for a User

Retrieves a list of profile sound file URLs and lengths for a specified user
## URL

GET https://api.soundboost.com/user/ {user id} /profile/sound

Where {user id} is the id of the user whose profile has the sound files 

## Query Parameters

| Parameter | Description | Type | Required | Notes |  
|:---------:|:-----------:|:----:|:--------:|:-----:|
| sortOrder | determines the order that the sound files are returned in| string | optional | Valid Values: mostRecent, earliest, shortest, longest. Default is mostRecent |  

Note: 
* ****mostRecent**** sorts files most recent to earliest.    
* ****Earliest**** sorts files earliest to most recent.  
* ****Shortest**** sorts files shortest to longest.  
* ****Longest**** sorts files longest to shortest. 

## Headers

| Header Name | Description | Required | Values |  
|:---------:|:-----------:|:----:|:--------:|
|  Bearer   | Access token| required  | See authorization section |    
|  Accept   | specifies application format for returned data | optional | Valid Values: application/xml and application/json. Default is application/json         |   
 

### Sample Request

GET https://api.soundboost.com/user/4056/profile/sound?sortOrder=shortest

Bearer: {access token}   
Accept: application/json


## Response

| Element |  | Description | Type | Notes |  
|:---------:|:--------:|:-----------:|:----:|:--------:|
|**soundFiles**|      | list of sound file information | array |          |
|           |   id      | new sound file id | integer |          |    
|           | url       |  the url of the sound file | string |      |      
|           |length   | length of the sound file | float | length in seconds, maximum 300 seconds|  

### Sample Response

{  
&nbsp;&nbsp;&nbsp;"soundFiles": [   
&nbsp;&nbsp;&nbsp;&nbsp;{  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"id": 23456,   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"url": "https://api.soundboost.com/profile/sound/23456.mp3",   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"length": 11.2  
&nbsp;&nbsp;&nbsp;&nbsp;},   
&nbsp;&nbsp;&nbsp;&nbsp;{   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"id": 24559,   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"url": "https://api.soundboost.com/profile/sound/24559.mp3",   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"length": 19.8  
&nbsp;&nbsp;&nbsp;&nbsp;}  
&nbsp;&nbsp;&nbsp;]  
}

## Status Codes and Errors

The following table lists the returned HTTP status codes.   

| Code | Description | Notes |    
|:---------:|:-----------:|:-------:|
| 200       |  OK         | sound file successfully added |                
| 401       | Unauthorized| Access token invalid |                  
| 413       | Request entity too large | Uploaded sound file longer than 5 minutes |                 
          
    