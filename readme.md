{\rtf1\ansi\ansicpg1252\cocoartf2868
\cocoatextscaling0\cocoaplatform0{\fonttbl\f0\fswiss\fcharset0 Helvetica;\f1\froman\fcharset0 TimesNewRomanPSMT;\f2\fswiss\fcharset0 Helvetica-Bold;
\f3\fswiss\fcharset0 Helvetica-Oblique;}
{\colortbl;\red255\green255\blue255;\red37\green95\blue166;\red11\green76\blue180;\red0\green0\blue0;
\red208\green220\blue208;\red0\green0\blue0;}
{\*\expandedcolortbl;;\cssrgb\c18039\c45490\c70980;\cssrgb\c1961\c38824\c75686;\cssrgb\c0\c0\c0;
\cssrgb\c85098\c88627\c85098;\cssrgb\c0\c0\c0\c84706;}
\paperw11900\paperh16840\margl1440\margr1440\vieww11520\viewh8400\viewkind0
\deftab720
\pard\pardeftab720\sa266\partightenfactor0

\f0\fs42\fsmilli21333 \cf2 \expnd0\expndtw0\kerning0
ShipOnline
\f1 \
\pard\pardeftab720\sa200\partightenfactor0

\f0\fs34\fsmilli17333 \cf2 Project URL
\f1 \
\pard\pardeftab720\sa200\qj\partightenfactor0
{\field{\*\fldinst{HYPERLINK "http://localhost/ShipOnline/shiponline.php"}}{\fldrslt 
\f0\fs26\fsmilli13333 \cf3 \ul \ulc3 http://localhost/ShipOnline/shiponline.php}}
\fs26\fsmilli13333 \cf4 \
\pard\pardeftab720\sa200\partightenfactor0

\f0\fs34\fsmilli17333 \cf2 How to Use the System
\f1 \
\pard\pardeftab720\li945\fi-567\sa160\partightenfactor0

\f0\fs26\fsmilli13333 \cf4 \'b7
\f1\fs18\fsmilli9333 \'a0\'a0\'a0\'a0\'a0\'a0\'a0 
\f0\fs26\fsmilli13333 Open shiponline.php - this is the ShipOnline home page with three links: Registration, Log-In and Administration.
\f1 \

\f0 \'b7
\f1\fs18\fsmilli9333 \'a0\'a0\'a0\'a0\'a0\'a0\'a0 
\f0\fs26\fsmilli13333 New customers: click Registration and complete the form (name, password, confirm password, email, contact phone). On success the system displays a generated customer number - keep a note of it, it is needed to log in.
\f1 \

\f0 \'b7
\f1\fs18\fsmilli9333 \'a0\'a0\'a0\'a0\'a0\'a0\'a0 
\f0\fs26\fsmilli13333 Existing customers: click Log-In and enter your customer number and password. On success you are redirected to the Request page.
\f1 \

\f0 \'b7
\f1\fs18\fsmilli9333 \'a0\'a0\'a0\'a0\'a0\'a0\'a0 
\f0\fs26\fsmilli13333 On the Request page, enter item details (description, weight 1-20kg from the drop-down), pick-up details (address, suburb, preferred date and time) and delivery details (receiver name, address, suburb, state). The pick-up date/time must be at least 24 hours from now and the pick-up time must be between 9:00 and 17:00. On success the system displays your request number and estimated cost, and emails a confirmation to the address used at registration.
\f1 \

\f0 \'b7
\f1\fs18\fsmilli9333 \'a0\'a0\'a0\'a0\'a0\'a0\'a0 
\f0\fs26\fsmilli13333 Administrators: click Administration to look up requests by a chosen request date or pick-up date. Choose the date, select "Request Date" or "Pick-up Date", and press Show. The matching requests are listed in a table, followed by the totals (number of requests and total revenue for a request date; number of requests and total weight for a pick-up date).
\f1 \
\pard\pardeftab720\sa200\partightenfactor0

\f0\fs34\fsmilli17333 \cf2 Database
\f1 \
\pard\pardeftab720\li960\fi-480\sa200\partightenfactor0

\f0\fs26\fsmilli13333 \cf4 \'b7
\f1\fs18\fsmilli9333 \'a0\'a0\'a0\'a0\'a0\'a0 
\f2\b\fs26\fsmilli13333 Two MySQL tables are used:
\f0\b0  
\f1 \
\pard\pardeftab720\li960\fi-960\sa200\partightenfactor0

\f0 \cf4 customer (customer number, name, password, email, contact phone) and request (request number, customer number, request date, item description, weight, pick-up address/suburb, pick-up date and time, receiver name, delivery address/suburb/state). 
\f1 \

\f0 The exact CREATE TABLE statements are provided in mysql_Table.txt.
\f1 \
\pard\pardeftab720\sa200\partightenfactor0

\f0\fs34\fsmilli17333 \cf2 Files in this Submission
\f1 \

\itap1\trowd \taflags1 \trgaph108\trleft-108 \trwWidth15789\trftsWidth3 \trbrdrt\brdrnil \trbrdrl\brdrnil \trbrdrr\brdrnil 
\clvertalt \clcbpat5 \clwWidth4684\clftsWidth3 \clbrdrt\brdrs\brdrw20\brdrcf6 \clbrdrl\brdrs\brdrw20\brdrcf6 \clbrdrb\brdrs\brdrw20\brdrcf6 \clbrdrr\brdrs\brdrw20\brdrcf6 \clpadl13 \clpadr13 \gaph\cellx4320
\clvertalt \clcbpat5 \clwWidth10992\clftsWidth3 \clbrdrt\brdrs\brdrw20\brdrcf6 \clbrdrl\brdrnil \clbrdrb\brdrs\brdrw20\brdrcf6 \clbrdrr\brdrs\brdrw20\brdrcf6 \clpadl13 \clpadr13 \gaph\cellx8640
\pard\intbl\itap1\pardeftab720\partightenfactor0

\f2\b\fs26\fsmilli13333 \cf4 File
\f1\b0 \cell 
\pard\intbl\itap1\pardeftab720\partightenfactor0

\f2\b \cf4 Description
\f1\b0 \cell \row

\itap1\trowd \taflags1 \trgaph108\trleft-108 \trwWidth15789\trftsWidth3 \trbrdrl\brdrnil \trbrdrr\brdrnil 
\clvertalt \clshdrawnil \clwWidth4684\clftsWidth3 \clbrdrt\brdrnil \clbrdrl\brdrs\brdrw20\brdrcf6 \clbrdrb\brdrs\brdrw20\brdrcf6 \clbrdrr\brdrs\brdrw20\brdrcf6 \clpadl13 \clpadr13 \gaph\cellx4320
\clvertalt \clshdrawnil \clwWidth10992\clftsWidth3 \clbrdrt\brdrnil \clbrdrl\brdrnil \clbrdrb\brdrs\brdrw20\brdrcf6 \clbrdrr\brdrs\brdrw20\brdrcf6 \clpadl13 \clpadr13 \gaph\cellx8640
\pard\intbl\itap1\pardeftab720\partightenfactor0

\f0 \cf4 shiponline.php
\f1 \cell 
\pard\intbl\itap1\pardeftab720\partightenfactor0

\f0 \cf4 Home page. Links to Registration, Log-In and Administration.
\f1 \cell \row

\itap1\trowd \taflags1 \trgaph108\trleft-108 \trwWidth15789\trftsWidth3 \trbrdrl\brdrnil \trbrdrr\brdrnil 
\clvertalt \clshdrawnil \clwWidth4684\clftsWidth3 \clbrdrt\brdrnil \clbrdrl\brdrs\brdrw20\brdrcf6 \clbrdrb\brdrs\brdrw20\brdrcf6 \clbrdrr\brdrs\brdrw20\brdrcf6 \clpadl13 \clpadr13 \gaph\cellx4320
\clvertalt \clshdrawnil \clwWidth10992\clftsWidth3 \clbrdrt\brdrnil \clbrdrl\brdrnil \clbrdrb\brdrs\brdrw20\brdrcf6 \clbrdrr\brdrs\brdrw20\brdrcf6 \clpadl13 \clpadr13 \gaph\cellx8640
\pard\intbl\itap1\pardeftab720\partightenfactor0

\f0 \cf4 register.php
\f1 \cell 
\pard\intbl\itap1\pardeftab720\partightenfactor0

\f0 \cf4 New customer registration validates input, checks email uniqueness, generates customer number, inserts into the customer table.
\f1 \cell \row

\itap1\trowd \taflags1 \trgaph108\trleft-108 \trwWidth15789\trftsWidth3 \trbrdrl\brdrnil \trbrdrr\brdrnil 
\clvertalt \clshdrawnil \clwWidth4684\clftsWidth3 \clbrdrt\brdrnil \clbrdrl\brdrs\brdrw20\brdrcf6 \clbrdrb\brdrs\brdrw20\brdrcf6 \clbrdrr\brdrs\brdrw20\brdrcf6 \clpadl13 \clpadr13 \gaph\cellx4320
\clvertalt \clshdrawnil \clwWidth10992\clftsWidth3 \clbrdrt\brdrnil \clbrdrl\brdrnil \clbrdrb\brdrs\brdrw20\brdrcf6 \clbrdrr\brdrs\brdrw20\brdrcf6 \clpadl13 \clpadr13 \gaph\cellx8640
\pard\intbl\itap1\pardeftab720\partightenfactor0

\f0 \cf4 login.php
\f1 \cell 
\pard\intbl\itap1\pardeftab720\partightenfactor0

\f0 \cf4 Existing customer login: checks customer number/password against the customer table, redirects to request.php on success.
\f1 \cell \row

\itap1\trowd \taflags1 \trgaph108\trleft-108 \trwWidth15789\trftsWidth3 \trbrdrl\brdrnil \trbrdrr\brdrnil 
\clvertalt \clshdrawnil \clwWidth4684\clftsWidth3 \clbrdrt\brdrnil \clbrdrl\brdrs\brdrw20\brdrcf6 \clbrdrb\brdrs\brdrw20\brdrcf6 \clbrdrr\brdrs\brdrw20\brdrcf6 \clpadl13 \clpadr13 \gaph\cellx4320
\clvertalt \clshdrawnil \clwWidth10992\clftsWidth3 \clbrdrt\brdrnil \clbrdrl\brdrnil \clbrdrb\brdrs\brdrw20\brdrcf6 \clbrdrr\brdrs\brdrw20\brdrcf6 \clpadl13 \clpadr13 \gaph\cellx8640
\pard\intbl\itap1\pardeftab720\partightenfactor0

\f0 \cf4 request.php
\f1 \cell 
\pard\intbl\itap1\pardeftab720\partightenfactor0

\f0 \cf4 Shipping request form (item, pick-up, delivery details). Validates input, calculates cost, inserts into the request table, and emails a confirmation to the customer.
\f1 \cell \row

\itap1\trowd \taflags1 \trgaph108\trleft-108 \trwWidth15789\trftsWidth3 \trbrdrl\brdrnil \trbrdrr\brdrnil 
\clvertalt \clshdrawnil \clwWidth4684\clftsWidth3 \clbrdrt\brdrnil \clbrdrl\brdrs\brdrw20\brdrcf6 \clbrdrb\brdrs\brdrw20\brdrcf6 \clbrdrr\brdrs\brdrw20\brdrcf6 \clpadl13 \clpadr13 \gaph\cellx4320
\clvertalt \clshdrawnil \clwWidth10992\clftsWidth3 \clbrdrt\brdrnil \clbrdrl\brdrnil \clbrdrb\brdrs\brdrw20\brdrcf6 \clbrdrr\brdrs\brdrw20\brdrcf6 \clpadl13 \clpadr13 \gaph\cellx8640
\pard\intbl\itap1\pardeftab720\partightenfactor0

\f0 \cf4 admin.php
\f1 \cell 
\pard\intbl\itap1\pardeftab720\partightenfactor0

\f0 \cf4 Administration page. Retrieves and displays requests by request date or by pick-up date, with totals (count, revenue or weight).
\f1 \cell \row

\itap1\trowd \taflags1 \trgaph108\trleft-108 \trwWidth15789\trftsWidth3 \trbrdrl\brdrnil \trbrdrr\brdrnil 
\clvertalt \clshdrawnil \clwWidth4684\clftsWidth3 \clbrdrt\brdrnil \clbrdrl\brdrs\brdrw20\brdrcf6 \clbrdrb\brdrs\brdrw20\brdrcf6 \clbrdrr\brdrs\brdrw20\brdrcf6 \clpadl13 \clpadr13 \gaph\cellx4320
\clvertalt \clshdrawnil \clwWidth10992\clftsWidth3 \clbrdrt\brdrnil \clbrdrl\brdrnil \clbrdrb\brdrs\brdrw20\brdrcf6 \clbrdrr\brdrs\brdrw20\brdrcf6 \clpadl13 \clpadr13 \gaph\cellx8640
\pard\intbl\itap1\pardeftab720\partightenfactor0

\f3\i \cf4 header.php
\f1\i0 \cell 
\pard\intbl\itap1\pardeftab720\partightenfactor0

\f0 \cf4 Shared header included on every page; displays the page title and student ID.
\f1 \cell \row

\itap1\trowd \taflags1 \trgaph108\trleft-108 \trwWidth15789\trftsWidth3 \trbrdrl\brdrnil \trbrdrt\brdrnil \trbrdrr\brdrnil 
\clvertalt \clshdrawnil \clwWidth4684\clftsWidth3 \clbrdrt\brdrnil \clbrdrl\brdrs\brdrw20\brdrcf6 \clbrdrb\brdrs\brdrw20\brdrcf6 \clbrdrr\brdrs\brdrw20\brdrcf6 \clpadl13 \clpadr13 \gaph\cellx4320
\clvertalt \clshdrawnil \clwWidth10992\clftsWidth3 \clbrdrt\brdrnil \clbrdrl\brdrnil \clbrdrb\brdrs\brdrw20\brdrcf6 \clbrdrr\brdrs\brdrw20\brdrcf6 \clpadl13 \clpadr13 \gaph\cellx8640
\pard\intbl\itap1\pardeftab720\partightenfactor0

\f3\i \cf4 mysql_Table.txt
\f1\i0 \cell 
\pard\intbl\itap1\pardeftab720\partightenfactor0

\f0 \cf4 MySQL CREATE TABLE statements for the customer and request tables.
\f1 \cell \lastrow\row
\pard\pardeftab720\partightenfactor0

\f0 \cf4 \'a0
\f1 \
}