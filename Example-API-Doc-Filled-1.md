# Post a Sound File to a User Profile  
Posts a sound file to a specified user profile

## URL

POST https://api.soundboost.com/profile/sound

## Headers

| Header Name | Description | Required | Values |  
|:-----------:|:------------:|:--------:|:--------:|
| Bearer      | Access Token | Required | See Authorization Section |    
| Content-Type| specifies sound file format | Optional | Valid Formats: audio/mpeg for mp3 or audio/x-wav for wav files. Default is audio/mpeg|   
| Accept      | specifies application format for returned data | optional | Valid Formats: application/json or application/xml. Default is application/json         |    


## POST Body
The Sound File

Note: The sound file must be 5 minutes or shorter
    


### Sample Request

POST https://api.soundboost/profile/sound

Bearer:{Access Token}   
Content-type:audio/mpeg   
Accept:application/json

## Response

| Element | Description | Type | Notes |  
|:---------:|:-----------:|:----:|:--------:|
|   id      | new sound file id | integer |          |         
|  length   | length of the sound file | float | length in seconds, maximum 300 seconds|    

### Sample Response

{  
   id:4056    
   length:20.1   
}
