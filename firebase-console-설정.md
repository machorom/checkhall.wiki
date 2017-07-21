firebase console 설정

https://console.firebase.google.com/
1. 프로젝트 추가. 
  프로젝트 이름 : checkhall
  국가 :  대한민국


2.Android 앱에 firebase 추가.
  패키지이름 : com.checkhall
  앱 닉네임 : checkhall

3. 구성요소 파일 다운로드 및 android 프로젝트에 추가. 




***



*Push 발송

메뉴얼 :https://firebase.google.com/docs/cloud-messaging/send-message?hl=ko#http_post_request

URL : https://fcm.googleapis.com/fcm/send


Method : POST

header : 
	"Content-Type": "application/json", 
	"Authorization": "key=AAAA73wQTRM:APA91bH0yllWvhnb0yJi0_qrKyPIIsix8xkMZqphY-4HHxHIBbpMeobWaGgMKyzKa_ruumYx8zzzHUsCBx-tnjnlysLn3XUkTQILa7AyFYLx_PmAXtZjDtxRh85ZJpYOtBNiGXZiKvTJ"


body:(url link가 있는경우 )
{ "to": "cCEVH--LDiE:APA91bFWeC5a-LuPhpAtneVXWZJKT0vqUdq1uPrhkPFF_8g-3dfCzpNBYYCoQkZUUWnCzFWZ_jN7_V1M1WixmiJzPHCISREPsHR_Iv85Gs2GY05AYtb9iEDXkC0Rksl03hQY7c0rsIrj", "data":{ "title": "title test44", "body": "content test44" , "click_action": "http://www.checkhall.com/member" }, "notification":{ "title": "title test33", "body": "content test33" , "click_action": "fcm.ACTION.HELLO" } }

body:(url link가 없는경우 )
{ "to": "cCEVH--LDiE:APA91bFWeC5a-LuPhpAtneVXWZJKT0vqUdq1uPrhkPFF_8g-3dfCzpNBYYCoQkZUUWnCzFWZ_jN7_V1M1WixmiJzPHCISREPsHR_Iv85Gs2GY05AYtb9iEDXkC0Rksl03hQY7c0rsIrj", "data":{ "title": "title test44", "body": "content test44" }, "notification":{ "title": "title test33", "body": "content test33" , "click_action": "fcm.ACTION.HELLO" } }


** data /  notification section의 title, body는 동일한 값을 사용하시면 됩니다. 
FCM이 app이 background와 foreground 상황에 따라 push방식이 다르게 설계되어 있네요..