# Scores

You should provide a **list** contains emails of your students, the **target name** and its **deadline** to get the scores. 

## POST
We should use `GET` with body to get the scores. It's wired to use `GET` with body, but the [RFC 7230 on HTTP/1.1](https://tools.ietf.org/html/rfc7230#section-3.3) says:
> Request message framing is independent of method semantics, even if the method does not define any use for a message body.

But a lot existing http library don't provide `GET` with body, so we use `POST`.

The endpoint should be: `https://test161.ops-class.org/api-v2/scores`

Body:
```json
{
  "target": "asst1",
  "deadline": "2016-03-16T15:12:26.365Z",
  "users": [
    {
      "email": "email1@buffalo.edu",
      "deadline": "2016-03-29T15:12:26.365Z"
    },
    { "email": "email2@buffalo.edu" },
    { "email": "email3@buffalo.edu" }
  ]
}
```

Response:
```json
[
  {
    "email": "email1@buffalo.edu",
    "score": 50,
    "submission_time": "2016-03-15T05:19:36.365Z",
    "tests": [
      {
        "name": "build",
        "points_avail": 0,
        "points_earned": 0
      },
      {
        "name": "RW Lock Test 4",
        "points_avail": 1,
        "points_earned": 1
      },
      {
        "name": "CV Test 5",
        "points_avail": 1,
        "points_earned": 1
      },
      {
        "name": "CV Test 4",
        "points_avail": 1,
        "points_earned": 1
      },
      {
        "name": "CV Test 3",
        "points_avail": 1,
        "points_earned": 1
      },
      {
        "name": "Lock Test 2",
        "points_avail": 1,
        "points_earned": 1
      },
      {
        "name": "Stoplight Test",
        "points_avail": 10,
        "points_earned": 10
      },
      {
        "name": "RW Lock Test 5",
        "points_avail": 1,
        "points_earned": 1
      },
      {
        "name": "CV Test 1",
        "points_avail": 4,
        "points_earned": 4
      },
      {
        "name": "Kernel Boot",
        "points_avail": 0,
        "points_earned": 0
      },
      {
        "name": "RW Lock Test 3",
        "points_avail": 1,
        "points_earned": 1
      },
      {
        "name": "Lock Test 3",
        "points_avail": 1,
        "points_earned": 1
      },
      {
        "name": "Lock Test 1",
        "points_avail": 8,
        "points_earned": 8
      },
      {
        "name": "RW Lock Test 2",
        "points_avail": 2,
        "points_earned": 2
      },
      {
        "name": "RW Lock Test 1",
        "points_avail": 5,
        "points_earned": 5
      },
      {
        "name": "Whalemating Test",
        "points_avail": 10,
        "points_earned": 10
      },
      {
        "name": "Semaphore Test",
        "points_avail": 0,
        "points_earned": 0
      },
      {
        "name": "CV Test 2",
        "points_avail": 3,
        "points_earned": 3
      }
    ]
  },
  {
    "email": "email2@buffalo.edu",
    "score": 49,
    "submission_time": "2016-03-08T18:51:12.365Z"
  },
  {
    "email": "email3@buffalo.edu",
    "score": 47,
    "submission_time": "2016-03-10T19:05:51.365Z"
  },
]
```

# Hide Students from leader boards

## GET

Get all hidden users for a particular target. 

Endpoint: `https://test161.ops-class.org/api-v2/hiddens/{target_name}`

Response:
```json
[
  "email1@buffalo.edu",
  "email2@buffalo.edu",
  "email3@buffalo.edu"
]
```

## POST

We should use `POST` to do **change** users hidden status:

Endpoint: `https://test161.ops-class.org/api-v2/hiddens`
The `hiddens` is not good, we should use nouns in the url, maybe `invisibles` is better.

Body:
```json
{
  "target": "asst1",
  "users": [
    {
      "email": "email1@buffalo.edu",
      "action": "hide"
    },
    {
      "email": "email2@buffalo.edu",
      "action": "show"
    },
    {
      "email": "email3@buffalo.edu",
      "action": "hide"
    }
  ]
}
```
or
```json
{
  "target": "asst1",
  "action": "show",
  "users": [
    {
      "email": "email1@buffalo.edu"
    },
    {
      "email": "email2@buffalo.edu"
    },
    {
      "email": "email3@buffalo.edu"
    }
  ]
}
```

Response:
```json
[
    {
      "email": "email1@buffalo.edu",
      "status": "hide"
    },
    {
      "email": "email2@buffalo.edu",
      "status": "show"
    },
    {
      "email": "email3@buffalo.edu",
      "status": "hide"
    }
]
```

# Authentication

We can use the token of our [test161 web app](https://test161.ops-class.org/profile) to authenticate two things:

1. It's a correct user.
2. It's a staff.

We may need to ask the staff its own email address to make sure the relationship of the staff and students.