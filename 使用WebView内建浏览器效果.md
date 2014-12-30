通过WebView来模拟浏览器效果 
代码片段：
 private WebView webView;
 webView = (WebView) findViewById(R.id.web_view);
 webView.getSettings().setJavaScriptEnabled(true);
 webView.setWebViewClient(new WebViewClient(){
   @Override
   public boolean shouldOverrideUrlLoading(WebView view, String url) {
      view.loadUrl(url);
      return true;
   }
 });
 webView.loadUrl("http://www.baidu.com");
Layout片段
 <WebView
         android:id="@+id/web_view"
         android:layout_width="match_parent"
         android:layout_height="match_parent"></WebView>