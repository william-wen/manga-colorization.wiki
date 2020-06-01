## POST /colorize
Stores the user's input image in the "uploads" directory and image directory and tag information in the db.
### Request
```
{
    "image": <file>
}
```

### Response
```
{
    "id": 1,
    "image_directory": "7100000.jpg",
    "predicted_main_tag": 27,
    "predicted_tags": [
        27,
        31,
        30
    ]
}
```
## GET /model-output
Returns the image to the user to validate whether it's good enough.
### Request
```
{
    "id": 1
}
```
### Response
{
    "image_serial": "7100000.jpg"
}
```
{
    "id": 1,
    "image_directory": "7100000.jpg",
    "predicted_main_tag": 27,
    "predicted_tags": [
        27,
        31,
        30
    ]
}
```
## PATCH /correct-output/:id
This endpoint is called when the output of the model is good enough. It copies the model output over to the ground truth, updates the main tag column in the "images" table, and stores tags in the "actual_tags" table.
### Request
```
{
	"actual_main_tag": 419,
	"tags": [419, 27, 48486]
}
```

### Response
```
"" (empty string)
```

/incorrect-output/:id
This endpoint is called when the output of the model is **NOT** good enough. It takes in a ground truth image and tags from a form.
### Request
```
{
    "image": <file>,
    "actual_main_tag": 419,
    "tags": [419, 27, 48486]
}
```

### Response
```
"" (empty string)
```