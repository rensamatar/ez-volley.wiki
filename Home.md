# Welcome to the EZ-volley wiki!

EZ-volley is the simple android project that you can understand how to use Volley Libs to make request with your API.

We have 
* _VolleySingleton.class_ A Singleton class.
* _VolleyRequest.class_  Static class to call an API.
* _VolleyResponseListener.class_ Handle callback from response.

In _VolleyRequest.class_ we have the static method

```public static void getArrayRequest(String url, final VolleyResponseListener listener)```{}

This method will call to API that return JSONArray with HTTP method _GET_.

```public static void getObjectRequest(String url, JSONObject body, final VolleyResponseListener listener){}```

This method will call to API that return JSONObject with HTTP method _GET_.

```public static void postObjectRequest(String url, JSONObject body, final VolleyResponseListener listener){}```

This method will call to API that return JSONObject with HTTP method _POST_.

```public static void putObjectRequest(String url, JSONObject body, final VolleyResponseListener listener){}```

This method will call to API that return JSONObject with HTTP method _PUT_.

```public static void deleteRequest(String url, final VolleyResponseListener listener) {}```

This method will call to API with HTTP method _DELETE_.

```public static void putStringRequest(String url, final VolleyResponseListener listener) {}```

This method will call to API that return JSONObject with HTTP method _PUT_.

** To prevent call to API multiple time or duplicate call when slow internet connection, we set RetryPolicy to

```jsonArrayRequest.setRetryPolicy(new DefaultRetryPolicy(0, -1, DefaultRetryPolicy.DEFAULT_BACKOFF_MULT));```