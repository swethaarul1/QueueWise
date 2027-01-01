# QueueWise
Queue system for clinics with live, experimental wait estimates.

Live demo: https://queuewise-c040f.web.app

Features: QR and reception check-in, Tamil/English visitor screens,
voice commands, token cancellation, staff and admin dashboards.

Limits: one shared queue for all services; predictions are trained
on simulated data.

# QueueWise: deploy steps

## Set up Firebase (once)
1. Go to console.firebase.google.com and click **Create project**. The free Spark plan is enough to start.
2. **Authentication > Get started > Sign-in method**: enable **Anonymous** and **Email/Password**.
3. **Firestore Database > Create database**: choose *production mode*, location `asia-south1` (Mumbai).
4. Web config: already done. It is in `public/config.js`.
5. **Authentication > Users > Add user** for each staff member. Copy that user's **User UID**.
6. **Firestore > Start collection** named `staff`. Use the UID as the **Document ID** and add a field `role` = `staff`.

## Deploy
1. Install Node.js (LTS) from nodejs.org.
2. Unzip this folder, open a terminal inside `queuewise`, and run:
```
npm install -g firebase-tools
firebase login
firebase deploy
```
3. Open the **Hosting URL** that is printed. The QR check-in tab builds its code from that address.

# Test checklist
Run this before patients use it.

## Should work
- [ ] On a phone with no account, scan the QR code and get a token.
- [ ] Staff log in, register at reception, call, complete, open and close counters.
- [ ] Emergency arrival and Close a counter raise the visitor's estimate and show a reason.
- [ ] A visitor tries a second token: "You already have a token today."
- [ ] After staff complete that token, the visitor can get a new one.
- [ ] The Display shows token numbers only.

## Should be refused
On the live site, in a **private window on a computer** (not logged in as staff), get a token, open the browser console (F12) and paste each line. Each must show **permission-denied**, or "Missing or insufficient permissions".
```
var db=firebase.firestore(), me=firebase.auth().currentUser.uid
db.collection('records').get().then(()=>console.log('BAD')).catch(e=>console.log(e.code))
db.doc('config/main').set({counters:[false,false,false,false]}).catch(e=>console.log(e.code))
db.doc('staff/'+me).set({role:'staff'}).catch(e=>console.log(e.code))
db.doc('active/someoneelse').get().catch(e=>console.log(e.code))
db.doc('seq/main').update({next:999}).catch(e=>console.log(e.code))
db.doc('tickets/fake').set({n:1,day:1,s:'lab',st:'waiting',o:-999999}).catch(e=>console.log(e.code))
db.collection('active').doc(me).get().then(a=>db.doc('tickets/'+a.data().tid).update({st:'serving',o:-999999})).catch(e=>console.log(e.code))
db.doc('active/'+me).delete().catch(e=>console.log(e.code))
```
- [ ] All eight attempts after the first line were refused.

## Know the limits
- "One token" means one per browser. Private windows or cleared data count as a new visitor.
- Don't use a visitor's phone for staff login.
- Queue numbers, service, status and order are readable by any visitor's browser; an emergency can be inferred from the order. Visit times and who owns a token are private.
- Old records stay in Firestore until you delete them.
- Clinic time is set to India time in `firestore.rules` and the page.
