## Welcome to the human-readable script for integration tests and demo videos!!

- pull down latest version of master branch
- `npm run burnthemall`
- `npm run burnthedb` get some seed data in there!
- `npm run dev`
- open `localhost:3000` in browser

> _Welcome to the Cobuy landing page! Oooo so pretty!_

- click `Register`
- create a new account with an email and password that you will remember later (can be real or fake)

> _A wild dashboard has appeared! It has a `Create your profile` task ability! Amaze!_

- click `Create Your Profile`
- click `Edit Profile`
- enter your most personal details
- click `Edit Avatar` 
- click `Choose File` and select your best face file
- crop that baby to maximise adorability
- click `Save Avatar` to immortalise yourself within a circle omg!
- click `Save Profile`
- click `Done` button in top right corner

> _OMG you completed your first task! High five!_

- click `Start Order`
- click `Complete Order Pre-Requisites`
- click `Finish pre-requisites for ordering`
- click `Setup group profile and members`
- click `Edit Profile`
- enter the details for your humble group, and do the avatar thing, as above (remember to click `Save Avatar` when you're done!)
- click `Save Profile`
- hit that `Next` button

> _Whoa! Fancy task switchy thing is asking you to `Invite Your Members`! Is this the future?! Your details should already be autofilled as the first member of your group - now invite your friends!_

- enter the name and email of one or more people as other members of your group (can be real or fake)
- ensure the check box is ticked for each member you want to add
- click `Invite Members`
- click `Next`
- `Done`!
- click `Setup supplier profile and products`
- click `Edit Profile`
- enter the details of a make-believe (or real, if you want) supplier, including the avatar doo-dad
- click `Save Profile`
- hit that `Next` button

> _Bonus level unlocked! Now you can add products to your supplier's product list! Incredible!_

- click `Create new product`
- click `Edit Product`
- enter details of a product, including a beautiful picture link
- click `Save Product`
- click `Add price specification`
- enter details for first price spec
- click `Add price specification` again!
- enter details for second price spec, with quantity greater than, and price less than, the first price spec
- click `Save price specifications`
- repeat the above block of instructions for at least two more products (so three in total)
- hit that `Next` button
- [`Done` and `Done` (and I mean done)](https://www.youtube.com/watch?v=lsAA-3F4NWs)

> _Keep going friend! You're almost there!_

- click `Start Order`
- select the group you setup just before
- click `Next`
- select the supplier you setup just before
- click `Next`
- select yourself as an admin
- click `Next`
- `Done` and `Done`!

> _Woosh! Back to the dashboard! A wild `Add Items To This Order` task has appeared! As a member of the group for which you just set up an order (words...), you can now place your own, unique-like-a-snowflake order <3_

- click `Add Items To This Order`

> _Basking in the glory of this glorious product list, you..._

- select the first product by hitting `Click Here`
- enter the quantities you "want to buy" at each price point
- click `Add` to add this product to your order
- do the same as above for as many other products as you like
- click `Done` when you're done...

> _You have reached the end of the ordering part of the journey... for now. Meanwhile, let's make sure we can log out and log back in again..._

- click the hamburger menu on the top left, and click `Log Out`
- click the `Sign In` button on the Cobuy landing page
- enter your email and password into the respective fields
- click `Sign In`

********

> _Congratulations! You did the things! Now we are going to test the live update feature, which as of 16/11/17, can only be tested with the seed data. So..._

- click the hamburger menu on the top left, and click `Log Out`
- click `Sign In` on the landing page
- enter _dan@rootsystems.nz_ in the email field
- enter _password_ in the password field
- click 'Sign In`

> The seed data means Dan has already created a profile and setup a group, supplier and products. Let's get this order started..._

- click `Start Order`

> _A `Complete Order Pre-Requisites` task appears! This is a bit silly since that stuff has already been set up, but until that's tidied up, let's roll with it..._

- click `Complete Order Pre-Requisites`
- click `Finish pre-requisites for ordering`
- click `Setup group profile and members`

> _Since we're just playing this silly game to get to the juicy bits, we don't need to actually set this stuff up, we just need to trick the app into thinking we have..._

- click `Done` in the top right hand corner
- click `Setup supplier profile and products`
- `Done` and `Done`

> _Now this is where it starts to get serious..._

- click `Start Order`
- select _Ruru Kahui Ako_ as the group
- click `Next`
- select _School Supplies R'Us_ as the supplier
- click `Next`
- select _Dan Lewis_ as an admin
- click `Next`
- `Done` and `Done`!

> _Woosh! Back to the dashboard again. An `Add Items To This Order` task has appeared.  Let's get ordering!_

- click `Add Items To This Order`

> _My, look at all these lovely products! Let's order some... but first! To test the live order update feature, we need to log in as another member of the "Ruru Kahui Ako" group. The current hack for this requires that we take note of the task route on this product screen, so..._

- highlight and copy the route in the address bar (it should look like `http://localhost:3000/tasks/#`)
- open a new **Incognito window** in your browser and position these two browser windows so you can see both at the same time
- go to `localhost:3000`
- click the `Sign In` button on the landing page
- enter _sarah@rootsystems.nz_ in the email field
- enter _password_ in the password field
- click 'Sign In`

> _At the moment there are no tasks assigned to Sarah on the dashboard, but..._

- paste the task route from Dan's product page into Sarah's incognito window address bar and hit `enter`

> _Ah! Now Sarah is looking at the same product list for the same order that Dan is looking at! Huzzah!_

- in Sarah's window, select `Laptop Pro 3` by hitting its `Click Here` button
- switch to Dan's window, and select `Laptop Pro 3` by hitting its `Click Here` button
- enter a quantity of _20_ for the first price point, and _40_ for the second
- click `Add` to add this product to Dan's order

> _Watch Sarah's window to see that Dan's laptop order displays - under the first price point it should say `Dan Lewis is buying 20`, and under the second price point it should say `Dan Lewis is buying 40`_

- in Dan's window, select `Laptop Pro 3` again by hitting its `Click Here` button 
- switch to Sarah's window, and enter a quantity of _30_ for the first price point, and _80_ for the second
- click `Add` to add this product to Sarah's order

> _Watch Dan's window to see that Sarah's laptop order displays - under the first price point it should say `Sarah Rogers is buying 30`, and under the second price point it should say `Sarah Rogers is buying 80`_





```
(new browser)
- sign in as another member
- create profile
- cast intents in open order at same time as original member is casting intents (i.e. demoing realtime)
- order closes (how? timer that we skip to in video?)
- admin sees order complete invoice
- admin sees order complete sheet breakdown by group member
```


---

### TODO to keep this current:

- add more data to demo data seed as needed

---