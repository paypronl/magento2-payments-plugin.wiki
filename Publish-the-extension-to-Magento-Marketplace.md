- Check [this PR](https://github.com/paypronl/magento2-payments-plugin/pull/3/files) for more detail 
- Command for making an archive
  ```
  cd magento2-payments-plugin
  zip -r magento2-payments-plugin.zip . -x 'README.md' -x '*.DS_Store' -x '*.git*' -x 'vendor/*' -x '*.zip'
  ```