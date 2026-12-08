# Downtown Donuts — CS208 Final Project
- Name: Diego Corvera
- GitHub: https://github.com/dcorvera22
- Term: Fall 2026

## Project Description
My full-stack web application for **Downtown Donuts**, built with **Express.js**, **MariaDB** (`mysql2`), **Pug**, and **hand-written CSS** 

## Setup Instructions
1. Setup MariaDB and Installing Dependencies

    Run these commands one by one in the terminal to setup the server.

        npm install
        npm audit fix
        ./setup_scripts/install_db.sh
        n
        y
        12345
        y
        y
        y
        y
        sudo service mariadb start
        sudo mysql -u root -p < ./setup_scripts/create_comments_table.sql
   
3. Start Server.

        npm start

## Design Decisions
- **Design Choices:** I decided to use the colors Chocolate Brown(#703313), Frosting Pink(#FF75B4), Warm Dough(#F0D6C4), Mint Glaze(#9FDAD5), and Espresso Ink(#2A1205). I used these colors to maintain a high contrast with the text making it navigatable. I also used Lobster for the font on the display headings and Montserrat for body text and menu pricing. This was to help give it a visual identity that would be consistant across mobile and desktop devices. 
- **AJAX/JSON API With Server-Rendered Pug Pages:** I decided to keep the initial page renders in PUG while backing comment creation and ten item pagination with /api/comments. Using fetch with JSON responses let me have the UI display friendly inline error banners on validation or network failures without having to dump users onto a raw error screen. 
- **Server-Side Validation, HTML Escaping, and Parameterized Queries:** With how the client checks fields before sending, I had the server trim the inputs and reject blank values and overly long strings. It also escapes HTML characters before inserting, and uses parameterized SQL placeholders to prevent SQL injections and unsafe markup rendering. 

## Edge Cases
- **Unreachable Server:** If the backend is stopped or the request fails over the network, comments.js catches the fetch error and renders a friendly alert message that explains to the user that the server could not be reached and their comment was not sent. I also had server routes also check database availability and return clean JSON error messages rather than exposing stack traces. 
- **Whitespace Only Input:** If someone enters a whitespace only input, both the client form handler and the /api/comments rout trim auther_name and commment_text with trim and reject values that are empty or contain only spaces. Which helps focus the relevant field and shows a clear validation message. 
- **Extremely Long Input:** To test this I made the comment text area intentionally avoid a hard browser maxlength attribute so large pasts can be tested directly. For how to combat the long input, I implemented a live character counter that tracks length in the UI, while I have both a client-side check and server-side length enforcement that rejects inputs exceeding the limit. 
- **Rapid Double Clicks on Submit:** I implemented it so when hitting submit it disables the submit button. It then updates the label to "Posting..." and sets an isSubmitting guard flag so duplicate clicks while a request is in process are ignored until the finally block resets. 

## Challenges and Learnings 
- **Unclosed Media Query Cascading into Later CSS Rules:** While I was styling /comments, the form labels stayed inline next to their input boxes and the comments metadata lacked the right spacing ever after adding the comments stylesheets rules. After long inspections through many files, I found that public/stylesheets/style.css showed that an earlier block of code was missing its clossing brackets causing the rules to be skipped inside that block. It was a simple mistake but cost me time to look through many files trying to figure out what was wrong. I honestly had to ask gemini to scan my code to help me find my error. 
- **Keeping Client and Server Validation in Sync Without Blocking Edge-Case Tests:** When I was building the comment form, I found that I struggled to implement a strict HTML maxlength attribute on the text but also allow me to paste text with more chracters than allowed to test the limit. It wasnt until I left the hard maxlength attribute out of the text area and implemented a limit on the client and server side to help me get past that limitation. 

## Citations
- Express.js Routing and Request/Response Documentation — https://expressjs.com/
- Pug Template Engine Reference & Syntax — https://pugjs.org/
- MariaDB & mysql2 Node.js Documentation — https://mariadb.org/kb/en/ and https://github.com/sidorares/node-mysql2
- MDN Web Docs (fetch(), FormData/JSON requests, CSS Grid/Flexbox, :focus-visible, and ARIA live regions) — https://developer.mozilla.org/
- Used Gemini occasionally for bug fixing. 
