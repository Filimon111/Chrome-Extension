# Leads tracker for Chrome

A Manifest V3 popup saves typed links and the current tab URL in local storage. The `tabs` permission lets the popup read the active tab URL.

## Run locally

Open `chrome://extensions`, enable Developer mode, choose **Load unpacked**, and select the folder containing `manifest.json`. Open Leads tracker from the extensions menu.

## Try it

Save `https://example.com` with Save Input, reopen the popup and try Save Tab. Double-click Delete All to clear popup storage. The layout loaded in Chromium. Extension permissions and tab capture were not tested.
