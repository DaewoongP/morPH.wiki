[참고](https://g-y-e-o-m.tistory.com/47)

```java
public class MainActivity extends AppCompatActivity {

    private static final int MY_PERMISSION_STORAGE = 1111;//퍼미션 요구

    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        checkPermission();//퍼미션 확인
    }

    private void checkPermission() {
        if (ContextCompat.checkSelfPermission(this, Manifest.permission.WRITE_EXTERNAL_STORAGE) != PackageManager.PERMISSION_GRANTED) {
            if(ActivityCompat.shouldShowRequestPermissionRationale(this, Manifest.permission.WRITE_EXTERNAL_STORAGE)){
                new AlertDialog.Builder(this)
                        .setTitle("권한 부여")
                        .setMessage("저장소 권한이 거부 되었습니다. 앱 실행을 원하시면 설정에서 권한을 직접 허용 하셔야 합니다.")
                        .setNeutralButton("설정", new DialogInterface.OnClickListener() {//앱 설정 버튼 제작
                            @Override
                            public void onClick(DialogInterface dialogInterface, int i) {
                                Intent intent = new Intent(Settings.ACTION_APPLICATION_DETAILS_SETTINGS);//앱 설정으로 이동
                                intent.setData(Uri.parse("package:" + getPackageName()));
                                startActivity(intent);
                            }
                        })
                        .setPositiveButton("확인", new DialogInterface.OnClickListener() {//확인 버튼 제작
                            @Override
                            public void onClick(DialogInterface dialogInterface, int i) {
                                finish();//앱종료
                            }
                        })
                        .setCancelable(false)
                        .create()
                        .show();
            }else{
                ActivityCompat.requestPermissions(this, new String[]{Manifest.permission.WRITE_EXTERNAL_STORAGE, Manifest.permission.READ_EXTERNAL_STORAGE}, MY_PERMISSION_STORAGE);
            }
        }
    }
    private void onRequestPermissionResult(int requestCode, @NonNull String[] permissions, @NonNull int[] grantResults) {
        switch (requestCode) {
            case MY_PERMISSION_STORAGE:
                for (int i = 0; i <grantResults.length; i++) {
                    //grantResults[] : 허용권한 = 0 , 거부권한 = -1
                    if (grantResults[i] < 0) {
                        Toast.makeText(MainActivity.this, "해당 권한을 활성화 하셔야 합니다.", Toast.LENGTH_SHORT).show();
                        return;
                    }
                }
                break;
        }
    }

}
```