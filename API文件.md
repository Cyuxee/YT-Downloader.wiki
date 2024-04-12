## 注意事項 
API文件也可以在打開API server後，直接在瀏覽器上輸入http://127.0.0.1:8000/docs看到
### ```GET /``` 
說明：這只是測試用而已
![image](https://github.com/wadxs90123/YT-Downloader/assets/85378478/88829732-b976-4753-86a9-140d21491f5b)

### ```POST /download```
說明：給他兩個參數，要下載的youtube網址和格式，格式有三種-mp3、mp4、wmv，回傳檔案的名字和訊息，名字的部份可以拿來當作另一個API的參數。
![image](https://github.com/wadxs90123/YT-Downloader/assets/85378478/26ce08a3-e1c6-482f-b590-ddea9d134e8b)
![image](https://github.com/wadxs90123/YT-Downloader/assets/85378478/00457762-c4eb-449c-8ddc-f4aa7c4e5634)

### ```GET /video/{video_id}```
說明：給他名字，回傳你檔案
![image](https://github.com/wadxs90123/YT-Downloader/assets/85378478/8b986cd0-ee58-46b7-b04f-0f410ba683c7)

### ```GET /video/{video_id}/name```
說明：給他名字，回傳你檔案的原始名
![image](https://github.com/wadxs90123/YT-Downloader/assets/85378478/b769b730-83eb-4cd3-a89d-b37517d3788d)
