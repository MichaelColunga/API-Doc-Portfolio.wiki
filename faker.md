# Client Oboarding Dashboard Database  

## Description   
> JPT Client Onboarding Dashboard Database  

## Schemas

| Schema | Description |  
|:------:|:-----------:|  
|[users_metadata](#users_metadata)|Contains information about the user, their progress through the dashboard, and information to display for them |
|[steps_metadata](#steps_metadata)|Contains information about the user's vehicle, meeting time, admin reference information for client dashboard progression, and  client Q&A content|
|[admins_metadata](#admins_metadata)| Contains admin contact information and authorized access level|  

***
## Tables   

### users_metadata  

|table|description|  
|:---:|:---------:|
|[user_data](#user_data)|Contains user ID token, name, email, and triggers for types of information to display|
|[progress_data](#progress_data)|Contains reference ID, and dashboard progress level|
|[quotes_data](#progress_data)|contains quote display information|  


***
### steps_metadata   
   
|table|description|  
|:---:|:---------:|
|[vehicle_data](#vehicle_data)|contains user inputted vehicle information|
|[meeting_data](#meeting_data)|contains user scheduled meeting information|
|[steps_data](#steps_data)|contains reference information for user progress level, page content, and what files are displayed|
|[questions_data](#questions_data)|contains questionnaire information and questionnaire progress|
|[response_data](#response_data)|contains user inputted responses to questions from questionnaire|   


***
### admins_metadata
|table|description|  
|:---:|:---------:|
|[admin_data](#admin_data)|contains assigned admin information|


***
## Columns

### user_data

| key | name | data type| references | description |  
|:---:|:----:|:--------:|:----------:|:-----------:|
|1|locant|integer| null| internal reference number|
|2|user_token|text|null|firebase generated ID number|
|3|user_name|text|null|user first name|
|4|user_email|text|null|user email|
|5|quote_counter|integer|null|tracks which quote to display|
|6|first_time_user|boolean|null|tracks which welcome screen to display|

### progress_data

| key | name | data type| references | description |  
|:---:|:----:|:--------:|:----------:|:-----------:|
|1|locant|integer|null|internal reference number|
|2|user_reference|integer|[user_data](#user_data) locant| reference number for cross table data comparison|
|3|progress_level|numeric|null|dashboard progress level including inter-stage steps|

### quotes_data

| key | name | data type| references | description |  
|:---:|:----:|:--------:|:----------:|:-----------:|
|1|locant|integer|null|internal reference number|
|2|quote|text|null|quote text string for display on user dashboard, cycles on reload of page|

### vehicle_data

| key | name | data type| references | description |  
|:---:|:----:|:--------:|:----------:|:-----------:|
|1|locant|integer|null|internal reference number|
|2|user_reference|integer|[user_data](#user_data) locant|reference number for cross table data comparison|
|3|vehicle_year|integer|null|client vehicle manufacturing year|
|4|vehicle_make|text|null|client vehicle make|
|5|vehicle_model|text|null|client vehicle model|
|6|vehicle_plate|text|null|client vehicle license plate number|
|7|insurance_name|text|null|client auto insurance company|
|8|insurance_number|text|null|client insurance number|
|9|vehicle_color|text|null|client vehicle color|
|10|insurance_expiry|date|null|client auto insurance expiration date|

### meeting_data

| key | name | data type| references | description |  
|:---:|:----:|:--------:|:----------:|:-----------:|
|1|locant|integer|null|internal reference number|
|2|user_reference|integer|[user_data](#user_data) locant|reference number for cross table data comparison|
|3|progress_level|real|null|dashboard progress level including inter-stage steps|
|4|meeting_detail|timestamp with time zone|scheduled meeting time, including time zone information|

### steps_data

| key | name | data type| references | description |  
|:---:|:----:|:--------:|:----------:|:-----------:|
|1|locant|integer|null|internal reference number|
|2|step_title|text|null|client dashboard progress stage title|
|3|has_questions|boolean|null|page has questions yes/no|
|4|user_reference|integer|[user_data](#user_data) locant|reference number for cross table data comparison|
|5|step_number|numeric|null|dashboard progress level including inter-stage steps|
|6|step_content|json|null|content such as PDFs, videos, images, to be displayed on dashboard page.|

### questions_data

| key | name | data type| references | description |  
|:---:|:----:|:--------:|:----------:|:-----------:|
|1|locant|integer|null|internal reference number|
|2|question_id|integer|[user_data](#user_data) locant|questionnaire ID number|
|3|question_data|json|null|question data, type(input, radio),content(question sentence),placeholder(optional, inside form fill box), option_list(type:radio only,)|
|4|is_active|boolean|null|indicates whether question is to be asked to selected client|
|5|question_number|integer|null|question number|
|6|is_archived|boolean|null|indicates whether question was archived by admin|




### response_data

| key | name | data type| references | description |  
|:---:|:----:|:--------:|:----------:|:-----------:|
|1|locant|integer|null|internal reference number|
|2|question_reference|integer|[questions_data](#questions_data) question_id|references question id to store answers with associated questions|
|3|user_reference|integer|[user_data](#user_data) locant|reference number for cross table data comparison|
|4|is_draft|boolean|null|indicates whether the question has been submitted, or if the form has been saved to complete later|
|5|answer_data|json|null|answer to question, stored as json string|

### admin_data

| key | name | data type| references | description |  
|:---:|:----:|:--------:|:----------:|:-----------:|
|1|locant|integer|null|internal reference number|
|2|admin_name|text|null|assigned client admin name|
|3|admin_email|text|null|assigned client admin email|
|4|admin_token|text|null|firebase generated id token|
|5|acces_level|integer|null|permitted access level, in numbers|