Note: the data model is not set yet.

```
{
	"variables": [],
	"info": {
		"name": "Patient API",
		"_postman_id": "58de664c-90ae-6ceb-5682-8a6969e6b03d",
		"description": "",
		"schema": "https://schema.getpostman.com/json/collection/v2.0.0/collection.json"
	},
	"item": [
		{
			"name": "Delete Patient",
			"request": {
				"url": "localhost:3000/patient/5aff8f62a5605609e3af9ffa",
				"method": "DELETE",
				"header": [],
				"body": {},
				"description": ""
			},
			"response": []
		},
		{
			"name": "Update Patient",
			"request": {
				"url": "localhost:3000/patient/5aff8f62a5605609e3af9ffa",
				"method": "PUT",
				"header": [
					{
						"key": "Content-Type",
						"value": "application/json",
						"description": ""
					}
				],
				"body": {
					"mode": "raw",
					"raw": "{\n\t\"name\":\"Dan\",\n\t\"age\":28\n}"
				},
				"description": ""
			},
			"response": []
		},
		{
			"name": "Get All Patients",
			"request": {
				"url": "localhost:3000/patients",
				"method": "GET",
				"header": [],
				"body": {},
				"description": ""
			},
			"response": []
		},
		{
			"name": "Create Patient",
			"request": {
				"url": "localhost:3000/patient",
				"method": "POST",
				"header": [
					{
						"key": "Content-Type",
						"value": "application/json",
						"description": ""
					}
				],
				"body": {
					"mode": "raw",
					"raw": "{\n\t\"name\":\"Dan\",\n\t\"age\":28\n}"
				},
				"description": "the data model is still in progress"
			},
			"response": []
		}
	]
}
```