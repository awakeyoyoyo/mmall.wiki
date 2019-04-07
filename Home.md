Welcome to the mmall wiki! 
this is web interface //.json to Restlet Client!


{
  "front-version": "2.19.1",
  "version": 3,
  "nodes": [
    {
      "type": "Project",
      "id": "379859bd-3010-47d0-9295-7475f608883e",
      "lastModified": "2019-04-07T23:10:54.359+08:00",
      "name": "mmall"
    },
    {
      "type": "Service",
      "id": "a8ac9a25-9d09-4a0b-8f99-231d08a037e1",
      "lastModified": "2019-04-07T21:35:18.021+08:00",
      "name": "manage/category",
      "parentId": "379859bd-3010-47d0-9295-7475f608883e"
    },
    {
      "type": "Request",
      "method": {
        "link": "http://tools.ietf.org/html/rfc7231#section-4.3.1",
        "name": "GET"
      },
      "body": {
        "formBody": {
          "overrideContentType": true,
          "encoding": "application/x-www-form-urlencoded",
          "items": []
        },
        "bodyType": "Text",
        "autoSetLength": true
      },
      "headersType": "Form",
      "uri": {
        "query": {
          "delimiter": "&",
          "items": [
            {
              "enabled": true,
              "name": "categoryName",
              "value": "新增的家用电器"
            }
          ]
        },
        "scheme": {
          "name": "http",
          "version": "V11"
        },
        "host": "localhost:8088",
        "path": "/manage/category/add_category.do"
      },
      "id": "44b30ca8-8be9-409a-b8be-332f29328ec9",
      "lastModified": "2019-04-07T21:54:12.649+08:00",
      "name": "add_category.do",
      "headers": [],
      "metaInfo": {
        "ownerId": "github|39197200"
      },
      "parentId": "a8ac9a25-9d09-4a0b-8f99-231d08a037e1"
    },
    {
      "type": "Request",
      "method": {
        "link": "http://tools.ietf.org/html/rfc7231#section-4.3.1",
        "name": "GET"
      },
      "body": {
        "formBody": {
          "overrideContentType": true,
          "encoding": "application/x-www-form-urlencoded",
          "items": []
        },
        "bodyType": "Text",
        "autoSetLength": true
      },
      "headersType": "Form",
      "uri": {
        "query": {
          "delimiter": "&",
          "items": [
            {
              "enabled": true,
              "name": "categoryId",
              "value": "100001"
            }
          ]
        },
        "scheme": {
          "name": "http",
          "version": "V11"
        },
        "host": "localhost:8088",
        "path": "/manage/category/get_category.do"
      },
      "id": "70ec8ec9-b190-431d-95c2-a0f73f8bf3b5",
      "lastModified": "2019-04-07T21:44:46.883+08:00",
      "name": "get_category.do",
      "headers": [],
      "metaInfo": {
        "ownerId": "github|39197200"
      },
      "parentId": "a8ac9a25-9d09-4a0b-8f99-231d08a037e1"
    },
    {
      "type": "Request",
      "method": {
        "link": "http://tools.ietf.org/html/rfc7231#section-4.3.1",
        "name": "GET"
      },
      "body": {
        "formBody": {
          "overrideContentType": true,
          "encoding": "application/x-www-form-urlencoded",
          "items": []
        },
        "bodyType": "Text",
        "autoSetLength": true
      },
      "headersType": "Form",
      "uri": {
        "query": {
          "delimiter": "&",
          "items": [
            {
              "enabled": true,
              "name": "categoryId",
              "value": "100001"
            }
          ]
        },
        "scheme": {
          "name": "http",
          "version": "V11"
        },
        "host": "localhost:8088",
        "path": "/manage/category/get_deep_category.do"
      },
      "id": "2ee3dd72-7c6f-4988-87d4-f20f3b538811",
      "lastModified": "2019-04-07T22:04:08.296+08:00",
      "name": "get_deep_category.do",
      "headers": [],
      "metaInfo": {
        "ownerId": "github|39197200"
      },
      "parentId": "a8ac9a25-9d09-4a0b-8f99-231d08a037e1"
    },
    {
      "type": "Request",
      "method": {
        "link": "http://tools.ietf.org/html/rfc7231#section-4.3.1",
        "name": "GET"
      },
      "body": {
        "formBody": {
          "overrideContentType": true,
          "encoding": "application/x-www-form-urlencoded",
          "items": []
        },
        "bodyType": "Text",
        "autoSetLength": true
      },
      "headersType": "Form",
      "uri": {
        "query": {
          "delimiter": "&",
          "items": [
            {
              "enabled": true,
              "name": "categoryId",
              "value": "100032"
            },
            {
              "enabled": true,
              "name": "categoryName",
              "value": "修改后的家用电器"
            }
          ]
        },
        "scheme": {
          "name": "http",
          "version": "V11"
        },
        "host": "localhost:8088",
        "path": "/manage/category/set_category_name.do"
      },
      "id": "4f17ada3-4e24-4a13-bc0f-c47a958325fa",
      "lastModified": "2019-04-07T22:01:28.154+08:00",
      "name": "set_category_name.do",
      "headers": [],
      "metaInfo": {
        "ownerId": "github|39197200"
      },
      "parentId": "a8ac9a25-9d09-4a0b-8f99-231d08a037e1"
    },
    {
      "type": "Service",
      "id": "677abb92-b026-41d2-b1c3-9fe34ced281e",
      "lastModified": "2019-04-07T22:04:25.507+08:00",
      "name": "manage/product",
      "parentId": "379859bd-3010-47d0-9295-7475f608883e"
    },
    {
      "type": "Request",
      "method": {
        "link": "http://tools.ietf.org/html/rfc7231#section-4.3.1",
        "name": "GET"
      },
      "body": {
        "formBody": {
          "overrideContentType": true,
          "encoding": "application/x-www-form-urlencoded",
          "items": []
        },
        "bodyType": "Text",
        "autoSetLength": true
      },
      "headersType": "Form",
      "uri": {
        "query": {
          "delimiter": "&",
          "items": [
            {
              "enabled": true,
              "name": "productId",
              "value": "27"
            }
          ]
        },
        "scheme": {
          "name": "http",
          "version": "V11"
        },
        "host": "localhost:8088",
        "path": "/manage/product/detail.do"
      },
      "id": "1a2043d6-82b8-4228-b674-e6fbae0ad877",
      "lastModified": "2019-04-07T22:25:40.488+08:00",
      "name": "detail.do",
      "headers": [],
      "metaInfo": {
        "ownerId": "github|39197200"
      },
      "parentId": "677abb92-b026-41d2-b1c3-9fe34ced281e"
    },
    {
      "type": "Request",
      "method": {
        "link": "http://tools.ietf.org/html/rfc7231#section-4.3.1",
        "name": "GET"
      },
      "body": {
        "formBody": {
          "overrideContentType": true,
          "encoding": "application/x-www-form-urlencoded",
          "items": []
        },
        "bodyType": "Text",
        "autoSetLength": true
      },
      "headersType": "Form",
      "uri": {
        "query": {
          "delimiter": "&",
          "items": []
        },
        "scheme": {
          "name": "http",
          "version": "V11"
        },
        "host": "localhost:8088",
        "path": "/manage/product/list.do"
      },
      "id": "d0935e12-6273-429f-85d9-2ff58e6bf9c2",
      "lastModified": "2019-04-07T22:07:08.067+08:00",
      "name": "list.do",
      "headers": [],
      "metaInfo": {
        "ownerId": "github|39197200"
      },
      "parentId": "677abb92-b026-41d2-b1c3-9fe34ced281e"
    },
    {
      "type": "Request",
      "method": {
        "requestBody": true,
        "link": "http://tools.ietf.org/html/rfc7231#section-4.3.3",
        "name": "POST"
      },
      "body": {
        "formBody": {
          "overrideContentType": true,
          "encoding": "multipart/form-data",
          "items": [
            {
              "enabled": true,
              "type": "File",
              "name": "upload_file"
            }
          ]
        },
        "bodyType": "Form",
        "autoSetLength": true
      },
      "headersType": "Form",
      "uri": {
        "query": {
          "delimiter": "&",
          "items": []
        },
        "scheme": {
          "name": "http",
          "version": "V11"
        },
        "host": "localhost:8088",
        "path": "/manage/product/richtext_img_upload.do"
      },
      "id": "407ff482-652a-4a32-b4e6-fe42a7653885",
      "lastModified": "2019-04-07T22:24:35.738+08:00",
      "name": "richtext_img_upload.do",
      "headers": [
        {
          "enabled": true,
          "name": "Content-Type",
          "value": "multipart/form-data"
        }
      ],
      "metaInfo": {
        "ownerId": "github|39197200"
      },
      "parentId": "677abb92-b026-41d2-b1c3-9fe34ced281e"
    },
    {
      "type": "Request",
      "method": {
        "link": "http://tools.ietf.org/html/rfc7231#section-4.3.1",
        "name": "GET"
      },
      "body": {
        "formBody": {
          "overrideContentType": true,
          "encoding": "application/x-www-form-urlencoded",
          "items": []
        },
        "bodyType": "Text",
        "autoSetLength": true
      },
      "headersType": "Form",
      "uri": {
        "query": {
          "delimiter": "&",
          "items": [
            {
              "enabled": true,
              "name": "categoryId",
              "value": "1"
            },
            {
              "enabled": true,
              "name": "name",
              "value": "三星洗衣机"
            },
            {
              "enabled": true,
              "name": "subtitle",
              "value": "三星大促销"
            },
            {
              "enabled": true,
              "name": "mainImage",
              "value": "sss.jpg"
            },
            {
              "enabled": true,
              "name": "subImages",
              "value": "test.jpg"
            },
            {
              "enabled": true,
              "name": "detail",
              "value": "detailtext"
            },
            {
              "enabled": true,
              "name": "price",
              "value": "1000"
            },
            {
              "enabled": true,
              "name": "stock",
              "value": "100"
            },
            {
              "enabled": true,
              "name": "status",
              "value": "1"
            }
          ]
        },
        "scheme": {
          "name": "http",
          "version": "V11"
        },
        "host": "localhost:8088",
        "path": "/manage/product/save.do"
      },
      "id": "017511c2-78fb-445b-95b7-0eee743483cb",
      "lastModified": "2019-04-07T23:00:05.415+08:00",
      "name": "save.do",
      "headers": [],
      "metaInfo": {
        "ownerId": "github|39197200"
      },
      "parentId": "677abb92-b026-41d2-b1c3-9fe34ced281e"
    },
    {
      "type": "Request",
      "method": {
        "link": "http://tools.ietf.org/html/rfc7231#section-4.3.1",
        "name": "GET"
      },
      "body": {
        "formBody": {
          "overrideContentType": true,
          "encoding": "application/x-www-form-urlencoded",
          "items": []
        },
        "bodyType": "Text",
        "autoSetLength": true
      },
      "headersType": "Form",
      "uri": {
        "query": {
          "delimiter": "&",
          "items": [
            {
              "enabled": true,
              "name": "productName",
              "value": "i"
            }
          ]
        },
        "scheme": {
          "name": "http",
          "version": "V11"
        },
        "host": "localhost:8088",
        "path": "/manage/product/search.do"
      },
      "id": "9e9560ad-f5a4-4a36-a59f-da6a59b8bc86",
      "lastModified": "2019-04-07T22:17:43.441+08:00",
      "name": "search.do",
      "headers": [],
      "metaInfo": {
        "ownerId": "github|39197200"
      },
      "parentId": "677abb92-b026-41d2-b1c3-9fe34ced281e"
    },
    {
      "type": "Request",
      "method": {
        "link": "http://tools.ietf.org/html/rfc7231#section-4.3.1",
        "name": "GET"
      },
      "body": {
        "formBody": {
          "overrideContentType": true,
          "encoding": "application/x-www-form-urlencoded",
          "items": []
        },
        "bodyType": "Text",
        "autoSetLength": true
      },
      "headersType": "Form",
      "uri": {
        "query": {
          "delimiter": "&",
          "items": [
            {
              "enabled": true,
              "name": "productId",
              "value": "27"
            },
            {
              "enabled": true,
              "name": "status",
              "value": "2"
            }
          ]
        },
        "scheme": {
          "name": "http",
          "version": "V11"
        },
        "host": "localhost:8088",
        "path": "/manage/product/set_sale_status.do"
      },
      "id": "6968d540-dbcc-460b-867a-af34a82813c3",
      "lastModified": "2019-04-07T22:27:54.239+08:00",
      "name": "set_sale_status.do",
      "headers": [],
      "metaInfo": {
        "ownerId": "github|39197200"
      },
      "parentId": "677abb92-b026-41d2-b1c3-9fe34ced281e"
    },
    {
      "type": "Request",
      "method": {
        "requestBody": true,
        "link": "http://tools.ietf.org/html/rfc7231#section-4.3.3",
        "name": "POST"
      },
      "body": {
        "formBody": {
          "overrideContentType": true,
          "encoding": "multipart/form-data",
          "items": [
            {
              "enabled": true,
              "type": "File",
              "name": "upload_file"
            }
          ]
        },
        "bodyType": "Form",
        "autoSetLength": true
      },
      "headersType": "Form",
      "uri": {
        "query": {
          "delimiter": "&",
          "items": []
        },
        "scheme": {
          "name": "http",
          "version": "V11"
        },
        "host": "localhost:8088",
        "path": "/manage/product/upload.do"
      },
      "id": "003be274-a3f8-4a2b-a83d-a9a50f708c34",
      "lastModified": "2019-04-07T22:22:36.747+08:00",
      "name": "upload.do",
      "headers": [
        {
          "enabled": true,
          "name": "Content-Type",
          "value": "multipart/form-data"
        }
      ],
      "metaInfo": {
        "ownerId": "github|39197200"
      },
      "parentId": "677abb92-b026-41d2-b1c3-9fe34ced281e"
    },
    {
      "type": "Service",
      "id": "ccc470d5-6f6c-4c59-b63c-a0c8179bdc7d",
      "lastModified": "2019-04-07T23:00:11.481+08:00",
      "name": "product",
      "parentId": "379859bd-3010-47d0-9295-7475f608883e"
    },
    {
      "type": "Request",
      "method": {
        "link": "http://tools.ietf.org/html/rfc7231#section-4.3.1",
        "name": "GET"
      },
      "body": {
        "formBody": {
          "overrideContentType": true,
          "encoding": "application/x-www-form-urlencoded",
          "items": []
        },
        "bodyType": "Text",
        "autoSetLength": true
      },
      "headersType": "Form",
      "uri": {
        "query": {
          "delimiter": "&",
          "items": [
            {
              "enabled": true,
              "name": "productId",
              "value": "28"
            }
          ]
        },
        "scheme": {
          "name": "http",
          "version": "V11"
        },
        "host": "localhost:8088",
        "path": "/product/detail.do"
      },
      "id": "49b9f664-bae8-4689-8ded-be56ce356394",
      "lastModified": "2019-04-07T23:10:54.359+08:00",
      "name": "detail.do",
      "headers": [],
      "metaInfo": {
        "ownerId": "github|39197200"
      },
      "parentId": "ccc470d5-6f6c-4c59-b63c-a0c8179bdc7d"
    },
    {
      "type": "Request",
      "method": {
        "link": "http://tools.ietf.org/html/rfc7231#section-4.3.1",
        "name": "GET"
      },
      "body": {
        "formBody": {
          "overrideContentType": true,
          "encoding": "application/x-www-form-urlencoded",
          "items": []
        },
        "bodyType": "Text",
        "autoSetLength": true
      },
      "headersType": "Form",
      "uri": {
        "query": {
          "delimiter": "&",
          "items": [
            {
              "enabled": true,
              "name": "keyword",
              "value": "i"
            },
            {
              "enabled": true,
              "name": "orderBy",
              "value": "price_asc"
            }
          ]
        },
        "scheme": {
          "name": "http",
          "version": "V11"
        },
        "host": "localhost:8088",
        "path": "/product/list.do"
      },
      "id": "56ded1ae-6a6d-4123-880a-e100a72fe245",
      "lastModified": "2019-04-07T23:01:31.528+08:00",
      "name": "list.do",
      "headers": [],
      "metaInfo": {
        "ownerId": "github|39197200"
      },
      "parentId": "ccc470d5-6f6c-4c59-b63c-a0c8179bdc7d"
    },
    {
      "type": "Scenario",
      "id": "c67f431f-9735-4c77-a816-2bf7b554729d",
      "lastModified": "2019-04-07T21:01:17.507+08:00",
      "name": "user",
      "requestOrder": [
        "login.do",
        "logout.do",
        "Request 3",
        "Request 4",
        "register.do",
        "Request 5",
        "check_valid.do",
        "Request 6",
        "get_user_info.do",
        "forget_get_question.do",
        "Request 7",
        "forget_check_answer.do",
        "Request 8",
        "forget_reset_password.do",
        "Request 9",
        "reset_password.do",
        "Request 10",
        "update_information.do",
        "Request 11",
        "get_information.do"
      ],
      "parentId": "379859bd-3010-47d0-9295-7475f608883e"
    },
    {
      "type": "Request",
      "method": {
        "requestBody": true,
        "link": "http://tools.ietf.org/html/rfc7231#section-4.3.3",
        "name": "POST"
      },
      "body": {
        "formBody": {
          "overrideContentType": true,
          "encoding": "application/x-www-form-urlencoded",
          "items": [
            {
              "enabled": true,
              "type": "Text",
              "name": "username",
              "value": "admin"
            },
            {
              "enabled": true,
              "type": "Text",
              "name": "password",
              "value": "123456789"
            }
          ]
        },
        "bodyType": "Form",
        "autoSetLength": true
      },
      "headersType": "Form",
      "uri": {
        "query": {
          "delimiter": "&",
          "items": []
        },
        "scheme": {
          "name": "http",
          "version": "V11"
        },
        "host": "localhost:8088",
        "path": "/user/login.do"
      },
      "id": "8265b59a-39c8-472d-8aaa-8dacc5f195f8",
      "lastModified": "2019-04-07T21:01:38.804+08:00",
      "name": "login.do",
      "headers": [
        {
          "enabled": true,
          "name": "Content-Type",
          "value": "application/x-www-form-urlencoded"
        }
      ],
      "metaInfo": {
        "ownerId": "github|39197200"
      },
      "parentId": "c67f431f-9735-4c77-a816-2bf7b554729d"
    },
    {
      "type": "Request",
      "method": {
        "requestBody": true,
        "link": "http://tools.ietf.org/html/rfc7231#section-4.3.3",
        "name": "POST"
      },
      "body": {
        "formBody": {
          "overrideContentType": true,
          "encoding": "application/x-www-form-urlencoded",
          "items": []
        },
        "bodyType": "Text",
        "autoSetLength": true
      },
      "headersType": "Form",
      "uri": {
        "query": {
          "delimiter": "&",
          "items": []
        },
        "scheme": {
          "name": "http",
          "version": "V11"
        },
        "host": "localhost:8088",
        "path": "/user/logout.do"
      },
      "id": "b7104169-57e8-49ba-b1e6-4672b5443b38",
      "lastModified": "2019-04-02T21:47:50.519+08:00",
      "name": "logout.do",
      "headers": [
        {
          "enabled": true,
          "name": "Content-Type",
          "value": "application/json"
        }
      ],
      "metaInfo": {
        "ownerId": "github|39197200"
      },
      "parentId": "c67f431f-9735-4c77-a816-2bf7b554729d"
    },
    {
      "type": "Request",
      "method": {
        "requestBody": true,
        "link": "http://tools.ietf.org/html/rfc7231#section-4.3.3",
        "name": "POST"
      },
      "body": {
        "formBody": {
          "overrideContentType": true,
          "encoding": "application/x-www-form-urlencoded",
          "items": [
            {
              "enabled": true,
              "type": "Text",
              "name": "username",
              "value": "lqhao"
            },
            {
              "enabled": true,
              "type": "Text",
              "name": "password",
              "value": "123456"
            },
            {
              "enabled": true,
              "type": "Text",
              "name": "email",
              "value": "admin@happymmall.com"
            },
            {
              "enabled": true,
              "type": "Text",
              "name": "phone",
              "value": "13316311153"
            },
            {
              "enabled": true,
              "type": "Text",
              "name": "question",
              "value": "问题"
            },
            {
              "enabled": true,
              "type": "Text",
              "name": "answer",
              "value": "回答"
            }
          ]
        },
        "bodyType": "Form",
        "autoSetLength": true
      },
      "headersType": "Form",
      "uri": {
        "query": {
          "delimiter": "&",
          "items": []
        },
        "scheme": {
          "name": "http",
          "version": "V11"
        },
        "host": "localhost:8088",
        "path": "/user/register.do"
      },
      "id": "1718fa35-f2ca-46d1-82fd-b2ed4c9ea3c8",
      "lastModified": "2019-04-07T20:46:32.235+08:00",
      "name": "register.do",
      "headers": [
        {
          "enabled": true,
          "name": "Content-Type",
          "value": "application/x-www-form-urlencoded"
        }
      ],
      "metaInfo": {
        "ownerId": "github|39197200"
      },
      "parentId": "c67f431f-9735-4c77-a816-2bf7b554729d"
    },
    {
      "type": "Request",
      "method": {
        "requestBody": true,
        "link": "http://tools.ietf.org/html/rfc7231#section-4.3.3",
        "name": "POST"
      },
      "body": {
        "formBody": {
          "overrideContentType": true,
          "encoding": "application/x-www-form-urlencoded",
          "items": [
            {
              "enabled": true,
              "type": "Text",
              "name": "str",
              "value": "lqhao"
            },
            {
              "enabled": true,
              "type": "Text",
              "name": "type",
              "value": "username"
            }
          ]
        },
        "bodyType": "Form",
        "autoSetLength": true
      },
      "headersType": "Form",
      "uri": {
        "query": {
          "delimiter": "&",
          "items": []
        },
        "scheme": {
          "name": "http",
          "version": "V11"
        },
        "host": "localhost:8088",
        "path": "/user/check_valid.do"
      },
      "id": "bd42b493-e1ed-4383-bdd3-3e0aa1e6f12b",
      "lastModified": "2019-04-07T20:50:11.414+08:00",
      "name": "check_valid.do",
      "headers": [
        {
          "enabled": true,
          "name": "Content-Type",
          "value": "application/x-www-form-urlencoded"
        }
      ],
      "metaInfo": {
        "ownerId": "github|39197200"
      },
      "parentId": "c67f431f-9735-4c77-a816-2bf7b554729d"
    },
    {
      "type": "Request",
      "method": {
        "requestBody": true,
        "link": "http://tools.ietf.org/html/rfc7231#section-4.3.3",
        "name": "POST"
      },
      "body": {
        "formBody": {
          "overrideContentType": true,
          "encoding": "application/x-www-form-urlencoded",
          "items": []
        },
        "bodyType": "Form",
        "autoSetLength": true
      },
      "headersType": "Form",
      "uri": {
        "query": {
          "delimiter": "&",
          "items": []
        },
        "scheme": {
          "name": "http",
          "version": "V11"
        },
        "host": "localhost:8088",
        "path": "/user/get_user_info.do"
      },
      "id": "59e775c3-2897-4d77-9a39-ca677a9f7680",
      "lastModified": "2019-04-07T20:51:14.396+08:00",
      "name": "get_user_info.do",
      "headers": [
        {
          "enabled": true,
          "name": "Content-Type",
          "value": "application/x-www-form-urlencoded"
        }
      ],
      "metaInfo": {
        "ownerId": "github|39197200"
      },
      "parentId": "c67f431f-9735-4c77-a816-2bf7b554729d"
    },
    {
      "type": "Request",
      "method": {
        "requestBody": true,
        "link": "http://tools.ietf.org/html/rfc7231#section-4.3.3",
        "name": "POST"
      },
      "body": {
        "formBody": {
          "overrideContentType": true,
          "encoding": "application/x-www-form-urlencoded",
          "items": [
            {
              "enabled": true,
              "type": "Text",
              "name": "username",
              "value": "admin"
            }
          ]
        },
        "bodyType": "Form",
        "autoSetLength": true
      },
      "headersType": "Form",
      "uri": {
        "query": {
          "delimiter": "&",
          "items": []
        },
        "scheme": {
          "name": "http",
          "version": "V11"
        },
        "host": "localhost:8088",
        "path": "/user/forget_get_question.do"
      },
      "id": "c5bb443e-cd7a-4a1c-bd01-b34cc5d1b58f",
      "lastModified": "2019-04-07T20:52:23.704+08:00",
      "name": "forget_get_question.do",
      "headers": [
        {
          "enabled": true,
          "name": "Content-Type",
          "value": "application/x-www-form-urlencoded"
        }
      ],
      "metaInfo": {
        "ownerId": "github|39197200"
      },
      "parentId": "c67f431f-9735-4c77-a816-2bf7b554729d"
    },
    {
      "type": "Request",
      "method": {
        "requestBody": true,
        "link": "http://tools.ietf.org/html/rfc7231#section-4.3.3",
        "name": "POST"
      },
      "body": {
        "formBody": {
          "overrideContentType": true,
          "encoding": "application/x-www-form-urlencoded",
          "items": [
            {
              "enabled": true,
              "type": "Text",
              "name": "username",
              "value": "admin"
            },
            {
              "enabled": true,
              "type": "Text",
              "name": "question",
              "value": "问题"
            },
            {
              "enabled": true,
              "type": "Text",
              "name": "answer",
              "value": "答案"
            }
          ]
        },
        "bodyType": "Form",
        "autoSetLength": true
      },
      "headersType": "Form",
      "uri": {
        "query": {
          "delimiter": "&",
          "items": []
        },
        "scheme": {
          "name": "http",
          "version": "V11"
        },
        "host": "localhost:8088",
        "path": "/user/forget_check_answer.do"
      },
      "id": "bb756c5d-bd6b-45a7-8b1c-194bad179af3",
      "lastModified": "2019-04-07T20:53:39.067+08:00",
      "name": "forget_check_answer.do",
      "headers": [
        {
          "enabled": true,
          "name": "Content-Type",
          "value": "application/x-www-form-urlencoded"
        }
      ],
      "metaInfo": {
        "ownerId": "github|39197200"
      },
      "parentId": "c67f431f-9735-4c77-a816-2bf7b554729d"
    },
    {
      "type": "Request",
      "method": {
        "requestBody": true,
        "link": "http://tools.ietf.org/html/rfc7231#section-4.3.3",
        "name": "POST"
      },
      "body": {
        "formBody": {
          "overrideContentType": true,
          "encoding": "application/x-www-form-urlencoded",
          "items": [
            {
              "enabled": true,
              "type": "Text",
              "name": "username",
              "value": "admin"
            },
            {
              "enabled": true,
              "type": "Text",
              "name": "passwordNew",
              "value": "123456"
            },
            {
              "enabled": true,
              "type": "Text",
              "name": "forgetToken",
              "value": "9f1e8339-8fe9-426d-bcfb-351af7535d0"
            }
          ]
        },
        "bodyType": "Form",
        "autoSetLength": true
      },
      "headersType": "Form",
      "uri": {
        "query": {
          "delimiter": "&",
          "items": []
        },
        "scheme": {
          "name": "http",
          "version": "V11"
        },
        "host": "localhost:8088",
        "path": "/user/forget_reset_password.do"
      },
      "id": "0ec583ff-4453-4ed2-a954-36785392b65d",
      "lastModified": "2019-04-07T20:55:59.926+08:00",
      "name": "forget_reset_password.do",
      "headers": [
        {
          "enabled": true,
          "name": "Content-Type",
          "value": "application/x-www-form-urlencoded"
        }
      ],
      "metaInfo": {
        "ownerId": "github|39197200"
      },
      "parentId": "c67f431f-9735-4c77-a816-2bf7b554729d"
    },
    {
      "type": "Request",
      "method": {
        "requestBody": true,
        "link": "http://tools.ietf.org/html/rfc7231#section-4.3.3",
        "name": "POST"
      },
      "body": {
        "formBody": {
          "overrideContentType": true,
          "encoding": "application/x-www-form-urlencoded",
          "items": [
            {
              "enabled": true,
              "type": "Text",
              "name": "passwordOld",
              "value": "123456"
            },
            {
              "enabled": true,
              "type": "Text",
              "name": "passwordNew",
              "value": "123456789"
            }
          ]
        },
        "bodyType": "Form",
        "autoSetLength": true
      },
      "headersType": "Form",
      "uri": {
        "query": {
          "delimiter": "&",
          "items": []
        },
        "scheme": {
          "name": "http",
          "version": "V11"
        },
        "host": "localhost:8088",
        "path": "/user/reset_password.do"
      },
      "id": "524cc6d6-4bcc-4b27-8856-41ac5686fe51",
      "lastModified": "2019-04-07T20:57:28.398+08:00",
      "name": "reset_password.do",
      "headers": [
        {
          "enabled": true,
          "name": "Content-Type",
          "value": "application/x-www-form-urlencoded"
        }
      ],
      "metaInfo": {
        "ownerId": "github|39197200"
      },
      "parentId": "c67f431f-9735-4c77-a816-2bf7b554729d"
    },
    {
      "type": "Request",
      "method": {
        "requestBody": true,
        "link": "http://tools.ietf.org/html/rfc7231#section-4.3.3",
        "name": "POST"
      },
      "body": {
        "formBody": {
          "overrideContentType": true,
          "encoding": "application/x-www-form-urlencoded",
          "items": [
            {
              "enabled": true,
              "type": "Text",
              "name": "email",
              "value": "123456@qq.com"
            },
            {
              "enabled": true,
              "type": "Text",
              "name": "phone",
              "value": "13316311153"
            },
            {
              "enabled": true,
              "type": "Text",
              "name": "question",
              "value": "有没有问题"
            },
            {
              "enabled": true,
              "type": "Text",
              "name": "answer",
              "value": "没有"
            }
          ]
        },
        "bodyType": "Form",
        "autoSetLength": true
      },
      "headersType": "Form",
      "uri": {
        "query": {
          "delimiter": "&",
          "items": []
        },
        "scheme": {
          "name": "http",
          "version": "V11"
        },
        "host": "localhost:8088",
        "path": "/user/update_information.do"
      },
      "id": "9e6ea047-b2bf-415f-b05b-8894b8db23fb",
      "lastModified": "2019-04-07T20:59:12.987+08:00",
      "name": "update_information.do",
      "headers": [
        {
          "enabled": true,
          "name": "Content-Type",
          "value": "application/x-www-form-urlencoded"
        }
      ],
      "metaInfo": {
        "ownerId": "github|39197200"
      },
      "parentId": "c67f431f-9735-4c77-a816-2bf7b554729d"
    },
    {
      "type": "Request",
      "method": {
        "requestBody": true,
        "link": "http://tools.ietf.org/html/rfc7231#section-4.3.3",
        "name": "POST"
      },
      "body": {
        "formBody": {
          "overrideContentType": true,
          "encoding": "application/x-www-form-urlencoded",
          "items": []
        },
        "bodyType": "Text",
        "autoSetLength": true
      },
      "headersType": "Form",
      "uri": {
        "query": {
          "delimiter": "&",
          "items": []
        },
        "scheme": {
          "name": "http",
          "version": "V11"
        },
        "host": "localhost:8088",
        "path": "/user/get_information.do"
      },
      "id": "cdbc8e79-0422-4606-9975-14e28a4f96e7",
      "lastModified": "2019-04-07T21:01:17.507+08:00",
      "name": "get_information.do",
      "headers": [
        {
          "enabled": true,
          "name": "Content-Type",
          "value": "application/json"
        }
      ],
      "metaInfo": {
        "ownerId": "github|39197200"
      },
      "parentId": "c67f431f-9735-4c77-a816-2bf7b554729d"
    }
  ]
}