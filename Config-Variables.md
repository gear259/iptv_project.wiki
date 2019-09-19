Config variables:


log_path=~/streamer.log service log path

log_level=INFO log level for service can be: levels

host=fastogt.com:6317 service host and port

http_host=fastogt.com:6317 hls server host and port

vods_host=fastogt.com:6317 vods server host and port

ttl_files=3600 time to clean up old vods files, to save disk space


Administration URL port (default 8080) `nano iptv_admin/app/config/config.py`

You can create a provider without email verification via script.
./scripts/create_provider.py --email=test@example.com --password=1234567 (password should be more than 6 symbols)
