firebase console 설정

https://console.firebase.google.com/
1. 프로젝트 추가. 
  프로젝트 이름 : checkhall
  국가 :  대한민국


2.Android 앱에 firebase 추가.
  패키지이름 : com.checkhall
  앱 닉네임 : checkhall

3. 구성요소 파일 다운로드 및 android 프로젝트에 추가. 



*Push 발송
메뉴얼 :https://firebase.google.com/docs/cloud-messaging/send-message?hl=ko#http_post_request
URL : https://fcm.googleapis.com/fcm/send

header : 
"Content-Type": "application/json",
"Content-Length": parseInt(body.length),
"Authorization": "key=AAAA73wQTRM:APA91bH0yllWvhnb0yJi0_qrKyPIIsix8xkMZqphY-4HHxHIBbpMeobWaGgMKyzKa_ruumYx8zzzHUsCBx-tnjnlysLn3XUkTQILa7AyFYLx_PmAXtZjDtxRh85ZJpYOtBNiGXZiKvTJ"


body :
{
"to": "fLs0FyBa9qc:APA91bGt_3MAqkZzchgfZGbiqQ-vFknpEIh8asRKxWgWTG834oLPFXzE7fPWao3-ZtWMvsYMkZ-_CmP-iQWYWttlqL5CwVopjj46HvKNMJ8M9WH9cHCYv3ivNGfYF3KOeFFrjQTRfGIv",
"data":{
"title": "Simple FCM Client",
"body": "This is a notification with only from web NOTIFICATION.",
"click_action": "fcm.ACTION.HELLO"
},
"priority": 10
}