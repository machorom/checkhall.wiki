check hall Project는 react-native 프로젝트로 기본적으로 Atom 을 이용한 개발을 가이드 합니다. 
( 그외의 툴을 이용한 개발은 자유입니다. )

1. react native getting started에 따라 설정합니다. 
https://facebook.github.io/react-native/docs/getting-started.html


2. git 소스 받기 

3. 실행하기(소스받은 경로에서 실행한다.)
   - 실행하기전 android emulator가 실행되어 있어야 한다.
   - 소스받은 경로에서 실행한다.  
$ react-native run-android
$ react-native log-android
   - 코드의 console.log에 찍힌 로그를 확인하기 위해 실행 한다.



======================================

** Android relase 설정 

keytool -genkey -v -keystore checkhall-release-key.keystore -alias checkhall-key-alias -keyalg RSA -keysize 2048 -validity 10000
keypass : 20170605

** apk 패키지 만들기 
경로는 D:\code\react\checkhall\android\app\build\outputs\apk
react-native run-android --variant=release


======================================

테스트 계정은 machorom@gmail.com /1234
