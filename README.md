# Barter.vg
[Barter.vg](https://barter.vg/) is a Web site that helps to match and organize PC video game trades, usually via game redemption codes or gift copies. This GitHub repository was set up to help track and hold discussion on site bugs, enhancements, and other issues.

## Reporting issues
**Click to [report a bug](https://github.com/bartervg/barter.vg/issues/new?template=bug_report.md) or [open a feature request](https://github.com/bartervg/barter.vg/issues/new?template=feature_request.md) using templates.**

Thank you for helping to make the site better! Please keep the following in mind:

1. Include background on your issue, if applicable. If this is a bug, what are some real-life cases where this issue occurs? If this is a feature request, what are some situations that would be enhanced by your new feature?
2. If you're reporting a bug, make sure you include detailed steps so your issue can be reproduced. Also include a description of the expected and actual results.
3. Search for your issue before posting. Duplicates may be closed.

## License
This project is licensed under the terms of the MIT license. Data and files not included in this repo may have different licenses.

### 修复了 counter offer 隐藏已完成或失败 offer 的问题

在 `js/utils.js` 中添加了 `validateCounterOffer` 函数，确保只有 proposed 或 pending 状态的 offer 可以被 counter。
