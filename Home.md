如果要更新应用程序中的UI元素，则必须在主线程中进行，否则会出现异常
    `    public Handler handler = new Handler() {
        @Override
        public void handleMessage(android.os.Message msg) {
            Log.d(ACTIVITY_TAG, "进入handleMessage" + msg.what);
            super.handleMessage(msg);
            switch (msg.what) {
                case UPDATE_MESSAGE:
                    String message = (String) msg.getData().get("message");
                    Toast.makeText(MainActivity.this, message, Toast.LENGTH_SHORT).show();
                    break;
                default:
                    break;
            }
        }
    };    `