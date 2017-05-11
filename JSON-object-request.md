In _VolleyRequest.class_ we have a GET method call

```
VolleyRequest.getObjectRequest(String url, JSONObject body, VolleyResponseListener listener);
```

You can make request to get JSON object easy with the sample code below.

The _Endpoints.GET_JSON_OBJECT_URL_ is your url that return JSON object. If you have some params you can add it too if not you can set to _null_.

```
VolleyRequest.getObjectRequest(Endpoints.GET_JSON_OBJECT_URL, null, new VolleyResponseListener() {
            @Override
            public void onError(final VolleyError error) {
                // Handle error request here
                runOnUiThread(new Runnable() {
                    @Override
                    public void run() {
                        Log.d(TAG, "_error response " + error.getMessage());
                    }
                });
            }

            @Override
            public void onResponse(Object response) {
                if (response instanceof JSONObject) {
                    JSONObject jsonObject = (JSONObject) response;

                    // Parse your json response here.
                    Log.d(TAG, "_response json object " + jsonObject.toString());
                }
            }

            @Override
            public void onNetworkResponse(final NetworkResponse response) {
                // Handle network response here.
                runOnUiThread(new Runnable() {
                    @Override
                    public void run() {
                        Log.d(TAG, "_network response code " + response.statusCode);
                    }
                });
            }
});
```