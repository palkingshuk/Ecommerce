# Orebi Shop (E-Commerce Frontend)

A shopping site frontend built with React. The whole project is inside `E-Commerce.zip`, so you need to extract it to see or run the code.

The footer credits [ReactBD](https://reactbd.com/) and links to the [noorjsdivs](https://github.com/noorjsdivs) GitHub profile.

There is no backend. Products are hard-coded in the source, and no form sends data anywhere.

## Features

- Home page with a banner, sale section, new arrivals, best sellers and special offers
- Shop page with pagination and a choice of how many products to show per page
- Product search by name in the header
- Product details page
- Cart with quantity controls, item removal, reset, subtotal and shipping charge
- Cart contents saved in the browser's local storage
- Sign in, sign up and contact forms with basic input checks

## Tech used

React 18 (Create React App), React Router 6, Redux Toolkit, redux-persist, Tailwind CSS, Framer Motion, react-slick and react-paginate.

## How to run

You need Node.js and npm.

```bash
git clone https://github.com/palkingshuk/Ecommerce.git
cd Ecommerce
unzip E-Commerce.zip
cd E-Commerce
npm install
npm start
```

On Windows you can extract the zip from File Explorer instead. The app opens at http://localhost:3000. No environment variables are needed.

`npm run build` creates a production build. The zip already includes an older one in `build/`.

## Structure inside the zip

```
E-Commerce/
  public/            static files
  src/
    App.js           routes and page layout
    assets/images/   product and banner images
    components/      header, footer, home sections, shop and product parts
    constants/       navigation links and product data
    pages/           one folder per page
    redux/           cart slice and store
  build/             production build
```

## Known limitations

- Sign in and sign up only show a message. No account is created or checked.
- Checkout leads to a placeholder page. There is no payment.
- The category, colour, brand and price lists on the shop page do not filter products. "Sort by", the list view button, the coupon box, "Compare" and "Add to Wish List" do nothing to the products or cart either.
- Adding to the cart from the product details page uses `productInfo.id`, but products only have `_id`. Different products added from that page get merged into one cart line. Adding from a product card works as intended.
- The About, Contact, Journal and product details pages expect data passed by an in-app link. Opening their URLs directly causes an error.
- Much of the text is placeholder text.
