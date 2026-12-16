# Shahporan Masjid Website

**The official website of Shahporan Masjid & Islamic Centre, a registered charity on Hackney Road, East London.**

🌐 **Live site:** [shahporanmasjid.uk](https://shahporanmasjid.uk)

The site is live and used by the masjid's community every day for prayer times, the Friday khutbah livestream, events and donations. It handles around 5,000 requests a day.

---

## What it does

**Prayer times**
- Today's prayer start and Jamā'ah times, pulled from the masjid's official MasjidBox timetable.
- A live countdown to the next prayer in the top bar, with the Hijri date shown alongside the Gregorian date.
- A full monthly timetable and downloadable PDF timetables, including Ramadan.

**Community**
- The Friday khutbah livestream on the masjid's YouTube channel.
- Pages for the Madrasah, the weekly study circles, activities, events and an introduction to Islam.
- A noticeboard for event posters and flyers.
- Downloadable forms for Madrasah admission, Nikah bookings and more.

**Donations & contact**
- Online donations through SumUp (card, Apple Pay and Google Pay), plus bank transfer details.
- A contact form that sends messages straight to the masjid's inbox through Web3Forms.

**Staff editing**
- Masjid staff can sign in and update events, downloads and other content in the page itself, without touching code.
- Staff sign in through Netlify Identity, and saved edits are committed to this repository through Netlify's Git Gateway, so no passwords or GitHub tokens are stored in the site's code.
- Edits from staff can be reviewed by an admin before they go live.

**Design**
- Mobile-friendly, with a slide-down menu on phones.
- Dark mode that remembers each visitor's choice.
- Accessible markup: semantic HTML, alt text and labelled buttons.

## Built with

| Area | Technology |
| --- | --- |
| Frontend | HTML, Tailwind CSS, vanilla JavaScript |
| Hosting | Netlify |
| Staff sign-in & editing | Netlify Identity, Git Gateway |
| Prayer times | MasjidBox embed, Aladhan API |
| Forms & payments | Web3Forms, SumUp |
| Development | AI-assisted development |

## My role

I'm the masjid's web developer. I planned and built this site to replace the masjid's old one, set up the hosting and domain, connected the prayer timetable, donation and contact services, and built the staff editing system so the masjid can keep the site up to date themselves. I continue to maintain it.

---

**Mohammed Hussain**, Computer Science student at Queen Mary University of London
[GitHub](https://github.com/mohammedhussain-dev)
