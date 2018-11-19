邮件设置
1. 系统设置里面配置一个发送邮件的账户

2. 进入archery容器,修改 /opt/archery/sql/notify.py 的异步调用模块
# 异步调用
def send_msg(audit_id, msg_type, **kwargs):
    logger.debug('异步发送消息通知，消息audit_id={}，msg_type={}'.format(audit_id, msg_type))
    #p = Thread(target=_send, args=(audit_id, msg_type), kwargs=kwargs)
    #p.start()
    _send(audit_id, msg_type, **kwargs)
