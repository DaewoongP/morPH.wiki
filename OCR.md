# OCR
## Optical Character Recognition
- 필기 또는 인쇄된 이미지에서 문자를 획득하여 기계가 읽기 가능한 텍스트로 변환하는게 목적.

## [이미지 요구사항](https://docs.microsoft.com/ko-kr/azure/cognitive-services/Computer-vision/concept-recognizing-text#ocr-optical-character-recognition-api)
### OCR API 작동 이미지 기준

- 이미지를 JPEG, PNG, GIF, BMP 형식 중 하나로 제공할것.
- 입력된 이미지의 크기는 50 * 50 ~ 4200 * 4200 (px) 사이로 제공할것.
- 90도 기준으로 최대 40도만큼의 회전각도 안으로 제공할것.
![OCR image rotate](https://docs.microsoft.com/ko-kr/azure/cognitive-services/Computer-vision/images/vision-overview-ocr.png)

### 주의 사항

- 텍스트가 많을수록 오류발생률 증가.
- 이미지의 타입에 따라 오류발생률 다름. (이부분은 실험을 통해 알아볼것)
- 서체에 따라 획득률이 다르므로 어느 서체에서 가장 확률이 높은지 알아볼것.
- 이미지 자체의 크기 (mb)에 따라 다를 수 있음.

## 참고

[여러언어 사용법](http://stackoverflow.com/questions/16508796/how-can-i-use-multiple-language-support-on-android-with-tesseract)

[전처리](https://creaby.tistory.com/category/개발/Tesseract)

[샘플](https://bluebead38.blogspot.com/2017/06/android-studio-opencv-tessseract-ocr.html)

[샘플 google OCR](https://github.com/GoogleCloudPlatform/cloud-vision/tree/master/android)
