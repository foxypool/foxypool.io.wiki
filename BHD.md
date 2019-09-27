[**HOME**](Home) > [**BHD**](BHD)

## Contents

- [How to bind to the pool?](#guide01)
- [How to log in?](#guide02)
- [How to change the DR?](#guide03)

## Guides

<a name="guide01" />

### How to bind to the pool?

1. Open your BHD wallet and let it sync till it is on the current
   height.
2. Change into the tab `Send` and select `Bind to`:
   [[/images/bhd-bind-1.png]]
3. Enter the pools address into the `Bind To` field.
4. Enter your plotterId passphrase into the `Plotter` field.
5. Change the `Valid Height` to 24 hours (288 blocks).
   [[/images/bhd-bind-2.png]]
6. Click on `Generate Bind Data` button.
7. Copy the plotterId and bind data is displayed and you can copy the
   bind data with the `Copy bind data` button.

  [[/images/bhd-bind-3.png]]

8. Open the [Foxy-Pool BHD web UI](https://bhd.foxypool.cf/bind) and
   enter your plotterId and the copied bind data.
9. Press the `Bind` button. [[/images/bhd-bind-4.png]]
10. If there is no more balance in the pool please send 0.2 BHD to the
    pools address and DM the tx id, your plotterId and the bind data to
    user `felixbrucker` on [Discord](https://discord.gg/gNHhn9y).

---

<a name="guide02" />

### How to log in?

1. Open the pools web ui and navigate to the `Settings` tab.
2. Enter your payout address.
3. Open the signing web app with the `Sign it here` link:
   [[/images/bhd-sign-1.png]]
4. Open your BHD wallet and open the debug console:
   [[/images/bhd-sign-2.png]]
5. Navigate to the `Console` tab and enter `getprimaryaddress` in the
   input field at the bottom.
6. Copy the printed address and enter `dumpprivkey <addr>` to get the
   private key of the address. **DO NEVER SHARE THIS KEY WITH ANYONE!**
   [[/images/bhd-sign-3.png]]
7. Copy the private key and paste it into the Foxy-Signing Web App:
   [[/images/bhd-sign-4.png]]
8. Copy the resulting Signature into the Foxy-Pool BHD `Message
   Signature` input field and press `Verify identity`:
   [[/images/bhd-sign-5.png]]

---

<a name="guide03" />

### How to change the DR?

1. First [log in](#guide02).
2. Click the `Set distribution ratio` button and then set your preferred
   DR: [[/images/bhd-dr-1.png]] [[/images/bhd-dr-2.png]]
3. To save click `Save`. **Note**: DR can only be changed every 4 hours
   and is active after the current block ended.
