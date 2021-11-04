## Usage

There are 3 different usage types: Selling, Renting and Leasing claims.

* Note: For commands reference, see [here](https://github.com/LcorpOfficial/LCC-Minecraft-Server/wiki/Getting-Around#real-estate-commands).

### Selling
Selling a claim transfers it to the buyer once bought. The seller loses all his right over the claim once sold. By default, a player cannot sell subclaim, since it's impossible to transfer ownership over a subclaim.

To sell a claim, you simply need to setup a sign as follows:
![re](https://user-images.githubusercontent.com/32039535/56852720-f319cb00-691e-11e9-8d43-0b398984f177.PNG)

The sign will then change into a selling sign:

![re](https://user-images.githubusercontent.com/32039535/56852734-18a6d480-691f-11e9-9190-946e411b4dfd.png)

Anyone can then access the sale information by **crouch+right clicking** the sign, and buy it by simply right clicking it.

Once bought, the sign is destroyed directly.

### Renting
Renting a claim or subclaim gives the buyer build access for a given period of time. At the end of this period of time, the rent is either renewed, which leaves the buyer build access, or not, and the player loses all access over the claim.

To put a claim for rent, you need to write a sign as follows:

![re](https://user-images.githubusercontent.com/32039535/56852800-e5187a00-691f-11e9-9c57-e2cfa8d68ba9.PNG)

The format for the duration is simple, first the weeks, then the days :

"1 week 2 days" means a total of 9 days
"2 weeks" means a total of 14 days
"3 day" means a total of 3 days
"12w 5d" means a total of 89 days (12*7 + 5)
"3d" means 3 days
and so on...
Again, the sign will then turn into a rent sign, that can be used just as the sell sign above.

Once rented, the sign will indicate who is renting the claim, and until when.

Automatic payments can be setup using the `/re renewrent [enable|disable]` command.

### Leasing
Leasing is close to renting, the difference being that at the end, the buyer gets to keep the claim. The lease is paid as multiple payments, split by a certain amount of time between each. If at some point, the buyer cannot pay (the payment is automatic), the lease is cancelled.

To create a lease for a claim, you only need to place a sign containing these details: 
![re](https://user-images.githubusercontent.com/32039535/56852912-54429e00-6921-11e9-978d-c33b4d928845.PNG)

This indicates a lease consisting of 3 payments of 10 dollars, each separated by one day.

Again, **crouch+right click** for information and **right click** to accept the lease contract. The sign will get destroyed as soon as someone accepts the contract.