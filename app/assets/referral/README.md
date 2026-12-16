# Referral artwork

The pictures of the Referral screens (`app/src/screens/referral-ui.js`), re-encoded as WebP from the masters in `tools/assets/referral/`
(`app-icon.png`, `fox-duo.png`, `fox-phone.png`, `head.png`). The coin and the cash picture are the Home's and the onboarding's
(`app/assets/home/`, `app/assets/onboarding/`); the reward popups (Referral/Claim popup) hold the onboarding's coin pile (Onboarding/Coin pile,
`app/assets/onboarding/coin-pile.webp`). There are no coins over a popup's top any more.

| File | Where it is used |
|---|---|
| `fox-duo.webp` | the two foxes in the Home invite banner and in the header of the referral pages |
| `fox-phone.webp` | the empty state of My referrals ("No friends yet") |
| `head.webp` | the white pattern on the blue header of the referral pages (the Quick Survey sheet's) |
| `app-icon.webp` | the app's icon in the push notification (Referral/Push notification), uncut: the app rounds it (`.rf-pi`) |
| `banner-bg.webp` | the Home invite banner's gradient (Referral/Home banner, Kind=Invite, from "Home · invite" in Bestplay_tests), drawn from Figma's gradient |
| `banner-rays.webp` | the rays and the glow over it (Figma's "fx", whole: the banner cuts it), apart so they can flicker and sway |
| `banner-fox-left.webp`, `banner-fox-right.webp`, `banner-fox-spark.webp` | the foxes of that banner, Figma's art whole (the banner cuts them at its edge) in three pieces of the same size, which put back together are the art: the left fox, the right fox (cut between their palms) and the lines over the high five, apart so they can high-five |
| `banner-cash.webp` | the cash in that banner's "Paid in cash" pill |
