### 添加前端负载均衡有，用域名访问报错

```
[2022-08-23 11:04:35 +0800] [32] [ERROR] Error handling request /favicon.ico
Traceback (most recent call last):
  File "/opt/venv4archery/lib/python3.9/site-packages/django/core/handlers/exception.py", line 47, in inner
    response = get_response(request)
  File "/opt/venv4archery/lib/python3.9/site-packages/django/utils/deprecation.py", line 113, in __call__
    response = self.process_request(request)
  File "/opt/venv4archery/lib/python3.9/site-packages/django/middleware/common.py", line 48, in process_request
    host = request.get_host()
  File "/opt/venv4archery/lib/python3.9/site-packages/django/http/request.py", line 137, in get_host
    raise DisallowedHost(msg)
django.core.exceptions.DisallowedHost: Invalid HTTP_HOST header: 'archery_xxx.xxx.com:9123'. The domain name provided is not valid according to RFC 1034/1035.

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "/opt/venv4archery/lib/python3.9/site-packages/django/core/handlers/exception.py", line 121, in get_exception_response
    response = callback(request, **{**param_dict, 'exception': exception})
  File "/opt/venv4archery/lib/python3.9/site-packages/django/utils/decorators.py", line 130, in _wrapped_view
    response = view_func(request, *args, **kwargs)
  File "/opt/archery/common/views.py", line 21, in bad_request
    return HttpResponseBadRequest(render(request, template_name))
  File "/opt/venv4archery/lib/python3.9/site-packages/django/shortcuts.py", line 19, in render
    content = loader.render_to_string(template_name, context, request, using=using)
  File "/opt/venv4archery/lib/python3.9/site-packages/django/template/loader.py", line 62, in render_to_string
    return template.render(context, request)
  File "/opt/venv4archery/lib/python3.9/site-packages/django/template/backends/django.py", line 61, in render
    return self.template.render(context)
  File "/opt/venv4archery/lib/python3.9/site-packages/django/template/base.py", line 168, in render
    with context.bind_template(self):
  File "/usr/local/python3/lib/python3.9/contextlib.py", line 119, in __enter__
    return next(self.gen)
  File "/opt/venv4archery/lib/python3.9/site-packages/django/template/context.py", line 244, in bind_template
    updates.update(processor(self.request))
  File "/opt/archery/common/utils/global_info.py", line 8, in global_info
    user = request.user
AttributeError: 'WSGIRequest' object has no attribute 'user'

```

可能的原因是域名不符合规范，django的domain不支持下划线"_"，可以尝试下修改域名
https://github.com/django/django/blob/0b8a0296bfd30748f08021834e95cdae241686e8/django/http/request.py#L28