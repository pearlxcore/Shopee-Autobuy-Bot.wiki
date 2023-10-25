1. Open "Element Editor" window.

![image](https://github.com/pearlxcore/Shopee-Autobuy-Bot/assets/36906814/5c99d030-3395-43bb-882f-bffdb202f9e4)

2. Determine the specific element on the Shopee website to be updated. For example 'Buy Now' button.

3. On Chrome browser, right-click on the element you want to update. In the context menu, select "Inspect Element." This opens Chrome's DevTools panel.

![image](https://github.com/pearlxcore/Shopee-Autobuy-Bot/assets/36906814/6887aedf-5554-4279-ad69-e47b08703dee)

4. The relevant HTML element for your selected element should be highlighted. Right-click on the highlighted element and in the context menu, choose "Copy" and then select "Copy XPath." This action will copy the Xpath of the element to your clipboard.

![image](https://github.com/pearlxcore/Shopee-Autobuy-Bot/assets/36906814/3f100df0-eeb7-469d-8e12-e53214ab474f)

5. Return to Element Editor window. Paste the Xpath that you copied in Step 4 using the keyboard shortcut (Ctrl+V or Command+V).

![image](https://github.com/pearlxcore/Shopee-Autobuy-Bot/assets/36906814/267bf016-490d-41d4-9030-b018a88724c5)

**You can use either of these formats :**

`//button[contains(@class, 'btn btn-solid-primary btn--l') and contains(text(), 'buy now')]`

`//*[@id="main"]/div/div[2]/div[1]/div[1]/div/div[2]/section[1]/section[2]/div/div[5]/div/div/button[2]`
