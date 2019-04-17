## MainActivity

<u>activity_main.xml은 사용하지 않고 java로만 되어있는 샘플코드이다.</u>

> 따라서 xml코드로 변경할 부분은 다 골라서 변경할것.

### onCreate

```java
Button input = new Button(this);
        input.setText("음성 입력");
        input.setOnClickListener(new View.OnClickListener(){
            @Override
            public void onClick(View v){
                inputVoice(txt);
            }
        });
        layout.addView(input);
        
```

> 버튼을 누르면 음성입력이 되는 방식인데, 자동으로 소리를듣고 소리가 나지않으면 끊는 방식으로 할것.
>
> > 대기시간 약 (1~2초)

```java
tts = new TextToSpeech(this, new TextToSpeech.OnInitListener() {
    @Override
    public void onInit(int status) {
        tts.setLanguage(Locale.KOREAN);
    }
});
```

> ```tts.setLanguage```함수를 설정에서 선택할 수 있게 하여 언어 설정

### AppCompatActivity

```java
private void replyAnswer(String input, TextView txt){
        try{
            if(input.equals("안녕")){
                txt.append("[앱] 누구세요?;\n");
                tts.speak("누구세요?",TextToSpeech.QUEUE_FLUSH,null);
            }
        }catch (Exception e) {
            toast(e.toString());
        }

    }
```

> '안녕' 이라는 단어를 듣고 append로 텍스트 출력 후 speak로 tts구현
>
> 프로젝트에서 텍스트 출력은 필요 없으므로 ```tts.speak```만 구현한다.



```java
public void inputVoice(final TextView txt){
    try {
        Intent intent = new Intent(RecognizerIntent.ACTION_RECOGNIZE_SPEECH);
        intent.putExtra(RecognizerIntent.EXTRA_CALLING_PACKAGE, this.getPackageName());
        intent.putExtra(RecognizerIntent.EXTRA_LANGUAGE, "ko-KR");

        final SpeechRecognizer stt = SpeechRecognizer.createSpeechRecognizer(this);
        stt.setRecognitionListener(new RecognitionListener() {
            
            ...
                
            @Override
                public void onResults(Bundle results) {
                    ArrayList<String> result = (ArrayList<String>) results.get(SpeechRecognizer.RESULTS_RECOGNITION);
                    txt.append("[나]"+result.get(0)+"\n");
                    replyAnswer(result.get(0), txt);
                    stt.destroy();
                }
             });
            stt.startListening(intent);

        } catch (Exception e){
            toast(e.toString());
        }
```

> 결과값에 내가 말한 단어에 [나]를 포함한 텍스트로 출력 후 ```stt.destroy();```로 break



## AndroidManifest.xml

### permission

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.RECORD_AUDIO"/>

...

<activity
	android:theme="@android:style/Theme.NoTitleBar.Fullscreen"/>
```

> INTERNET 퍼미션 필요.
>
> ```android:theme="@android:style/Theme.NoTitleBar.Fullscreen"/>```
>>위쪽에 생기는 타이틀바 제거

