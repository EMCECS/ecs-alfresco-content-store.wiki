Welcome to the ecs-alfresco-content-store wiki!

## Debugging plugin and Alfresco failures

If the plugin fails, it is usually because of a problem with the ECS connection. To find the root cause, search for the first FATAL error in the log. That will usually tell you what the problem was.

If Alfresco fails because it cannot find content, it is most likely that the plugin was not installed before you first ran Alfresco. Changing to a new primary storage once any data has been stored will always break your Alfresco deployment, and Alfresco uses primary storage during startup, before any user has done anything. There is no workaround for this. The only fix is to reinstall Alfresco and then reinstall the plugin BEFORE you start Alfresco.


## Configuring the plugin

You configure the alfresco content store plugin by adding lines to `alfresco-global.properties` in your alfresco installation. Here are the configuration lines for the plugin.

    #where to store the data
    ecss3.bucketName=
    #threshold for multipart file upload (bytes).
    ecss3.large_file_upload_threshold=10485760
    #part size when using multipart file upload (bytes).
    ecss3.large_file_part_size=3145728
    #configuration parameters for the ecs client
    ecss3.config_uri=
    #configuration parameters for the ecs client - legacy version
    ecss3.endpoint=
    ecss3.access_key=
    ecss3.secret_key=
    ecss3.enable_vhost=
    ecss3.smart_client=

You always need to specify a unique bucket name for storing your alfresco data. Most instances should use the default values for the large file upload threshold and part size, although you may modify those to fine-tune your performance. You specify most of the remaining client configuration parameters by setting either the config uri property, or the remaining 5 properties. Information on these parameters may be found at the URL below, except for `endpoint`, which is the base S3 URL, e.g., `https://my-s3-server.my_company.com`.

https://github.com/EMCECS/ecs-object-client-java/wiki/Config-URI-format