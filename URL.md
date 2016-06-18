#URL design

###program

|NUM|URL|METHOD|DISCRIPTION|
|:-:|:-:|:----:|:----------|
|1  |/api/program/             |GET|ALL program list|
| ..|/api/program/:id/         |GET|id's program|
|2  |/api/program/get_pagenate/|GET|pagination list|
|3  |/api/program/stage/       |GET|category 1 list|
|4  |/api/program/stall/       |GET|category 2 list|
|5  |/api/program/room/        |GET|category 3 list|
|6  |/api/program/lab/         |GET|category 4 list|
|7  |/api/program/ranking/     |GET|order vote num|

###vote

|NUM|URL|METHOD|DISCRIPTION|
|:-:|:-:|:----:|:----------|
|1  |/api/vote/add     |POST|program's vote++|{"pk":id}
|2  |/api/vote/delete  |POST|program's vote--|{"pk":id}


