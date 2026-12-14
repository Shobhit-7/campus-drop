# Campus Drop

[Try the live prototype](https://campus-drop-shobhit.onrender.com/)

Campus Drop is a student proposal for Swiggy Food for Thought 2.0. When mess dinner doesn't appeal or the kitchen has closed, hostel students can choose a hot meal under ₹100 and collect it at a shared gate pickup.

## How a drop works

Students choose the same kitchen, hostel gate and delivery window. The prototype offers ₹0 delivery on carts of ₹50 or more. A batch needs five orders before cutoff and holds up to ten. A group sharing one cart counts as one order.

Friends can split a cart between up to eight people. The app calculates shares in paise and distributes any remainder one paisa at a time. A ₹50 bill split three ways comes to ₹16.67, ₹16.67 and ₹16.66.

## Try the demo

1. Select North Hostel and the 8:30 PM window. Four demo orders are already waiting.
2. Add a ₹35 aloo paratha. Accept the ₹15 cola suggestion to reach the minimum.
3. Go to demo checkout. Pay solo or enable group payment and add friends.
4. Preview each share using QR or the simulated UPI screen. Confirm each payment in the original checkout and select **Place demo order**.
5. Open the pilot console. Start packing, dispatch the rider and mark the order ready at the gate. Check the pickup code and simulate collection.

To test a missed cutoff, start a fresh session and select the 11:30 PM window. Place a demo order, open the pilot console and select **Simulate cutoff**. Choose another window with the cart saved.

## Run locally

Clone the repository and serve the directory with Python 3.


```sh
git clone https://github.com/Shobhit-7/campus-drop.git
cd campus-drop
python -m http.server 8000
```

Open [localhost:8000](http://localhost:8000). The single HTML file includes the styles, JavaScript, food images and QR generator. See [QR license](./qr-license.txt) for attribution.

## Pilot assumptions

The pilot console estimates fulfilment cost per order as ₹60 divided by the batch size plus ₹2 handling. At five orders that is ₹14 per order. A campus pilot would need to measure demand per gate, pickup times, repeat orders and whether incremental contribution covers that cost.

## Prototype scope

Menus, prices, hostels and reservations are examples. State lives in the current browser session and resets on refresh. QR codes open a preview. Payments, dispatch and pickup are simulated. Live Swiggy MCP, merchant payments and cross-device order updates are not connected.

Built by Shobhit Shukla.
