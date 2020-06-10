We provides a number of APIs for developers to access our service from their application or website. 

# `homework.php`: Fetch the homework list

## Request

### Type

GET

### Fields

None

## Feedback

A piece of JSON which is an array containing a number of objects with the homework title as the member `title`, the upload keyword as the member `directory`, the deadline date as the member `deadline` and the number of students who have submitted this homework as the member `count`. 

The following is an example: 

```json
[
	{
		"0": "C++ Source Code",
		"title": "C++ Source Code",
		"1": "C++_sourse_code",
		"directory": "C++_sourse_code",
		"2": "2020-06-10",
		"deadline": "2020-06-10",
		"count": 1
	},
	{
		"0": "C++ Experiment Report (word)",
		"title": "C++ Experiment Report (word)",
		"1": "C++_report",
		"directory": "C++_report",
		"2": "2020-06-10",
		"deadline": "2020-06-10",
		"count": 1
	},
	{
		"0": "\u7b2c\u5341\u56db\u6b21\u5927\u7269\u4f5c\u4e1a",
		"title": "\u7b2c\u5341\u56db\u6b21\u5927\u7269\u4f5c\u4e1a",
		"1": "\u7b2c\u5341\u56db\u6b21\u5927\u7269\u4f5c\u4e1a",
		"directory": "\u7b2c\u5341\u56db\u6b21\u5927\u7269\u4f5c\u4e1a",
		"2": "2020-06-03",
		"deadline": "2020-06-03",
		"count": 28
	}
]
```

# `verify.php`: Verify the submission status for specified homework of specified student

## Request

### Type

POST

### Fields

| Name        | Type       | Description                                                                               |
| ----------- | ---------- | ----------------------------------------------------------------------------------------- |
| `StuName`   | **String** | Name of the student                                                                       |
| `StuNumber` | **String** | Student number of the student                                                             |
| `WorkTitle` | **String** | Upload keyword (field `directory` in the JSON from `homework.php`) of the target homework |

## Feedback

A piece of plain text explaining the submission status. HTTP Status also helps to determine the status. 

| HTTP Status Code            | Description                                                       |
| --------------------------- | ----------------------------------------------------------------- |
| `200 OK`                    | The student has already submitted the specified homework.         |
| `400 Bad Request`           | The student has not submitted the specified homework yet.         |

# `upload.php`: Upload the homework

## Request

### Type

POST

### Fields

| Name        | Type       | Description                                                                               |
| ----------- | ---------- | ----------------------------------------------------------------------------------------- |
| `StuName`   | **String** | Name of the student                                                                       |
| `StuNumber` | **String** | Student number of the student                                                             |
| `WorkTitle` | **String** | Upload keyword (field `directory` in the JSON from `homework.php`) of the target homework |
| `WorkFile`  | **File**   | Uploading homework file                                                                   |

## Feedback

A piece of plain text explaining the uploading status or the error. HTTP Status also helps to locate the error. 

| HTTP Status Code            | Description                                                       |
| --------------------------- | ----------------------------------------------------------------- |
| `200 OK`                    | The homework is uploaded successfully.                            |
| `400 Bad Request`           | The file cannot be parsed.                                        |
| `403 Forbidden`             | The student name or number is wrong.                              |
| `409 Conflict`              | The submit date is later than the deadline.                       |
| `500 Internal Server Error` | The server failed to move the uploaded file to the target folder. |

# `download.php`: Pack up & download the homework

## Request

### Type

POST

### Fields

| Name        | Type       | Description                                                                               |
| ----------- | ---------- | ----------------------------------------------------------------------------------------- |
| `Password`  | **String** | The administrator password                                                                |
| `WorkTitle` | **String** | Upload keyword (field `directory` in the JSON from `homework.php`) of the target homework |

## Feedback

A zip file containing all files submitted to the specified homework when succeeded. 

A piece of plain text explaining the error when failed. HTTP Status also helps to locate the error. 

| HTTP Status Code            | Description                                                        |
| --------------------------- | ------------------------------------------------------------------ |
| `400 Bad Request`           | The target homework does not exist or no files has been submitted. |
| `403 Forbidden`             | The administrator password is wrong.                               |
| `500 Internal Server Error` | The server failed to pack up the files.                            |

# `modify.php`: Modify the student list or the homework list

## Request

### Type

POST

### Fields

| Name        | Type                          | Description                                                                                                                               |
| ----------- | ----------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `Password`  | **String**                    | The administrator password                                                                                                                |
| `Mode`      | `"insert"` or `"delete"`      | The modification mode, to add/remove something to/from the database                                                                       |
| `Target`    | `"homeworks"` or `"students"` | The modification target, the modify target is a student/piece of homework                                                                 |
| `Name`      | **String**                    | **Only available when** `Target = "students"`, name of the student                                                                        |
| `Number`    | **String**                    | **Only available when** `Target = "students"`, student number of the student                                                              |
| `Title`     | **String**                    | **Only available when** `Target = "homeworks"`, title of the target homework                                                              |
| `Directory` | **String**                    | **Only available when** `Target = "homeworks"`, upload keyword (field `directory` in the JSON from `homework.php`) of the target homework |
| `Deadline`  | **Date**                      | **Only available when** `Target = "homeworks"`, deadline date of the target homework                                                      |

## Feedback

A piece of plain text explaining the uploading status or the error. HTTP Status also helps to locate the error. 

| HTTP Status Code            | Description                                                      |
| --------------------------- | ---------------------------------------------------------------- |
| `200 OK`                    | The modification is applied successfully.                        |
| `400 Bad Request`           | The server cannot understand the request.                        |
| `403 Forbidden`             | The administrator password is wrong.                             |
| `500 Internal Server Error` | The server failed to apply the modification due to MySQL errors. |