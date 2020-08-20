check [this PR](https://github.com/paypronl/magento2-payments-plugin/pull/3/commits/fbf5868d71ad6b9e1bf8f73858fb479ed790ac05) for more detail 
zip command
```
cd magento2-payments-plugin
zip -r magento2-payments-plugin.zip . -x 'README.md' -x '*.DS_Store' -x '*.git*' -x 'vendor/*' -x '*.zip'
```