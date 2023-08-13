`/*########################################## Header start ##########################################################*/
header {
  background-color: var(--primary-color);
  padding: 15px 0;
}
header a,
header span {
  color: var(--NavBar-color) !important;
  display: -webkit-box;
  display: -ms-flexbox;
  display: flex;
  -webkit-box-align: center;
      -ms-flex-align: center;
          align-items: center;
}
header .max-width {
  display: -webkit-box;
  display: -ms-flexbox;
  display: flex;
  -webkit-box-orient: horizontal;
  -webkit-box-direction: normal;
      -ms-flex-direction: row;
          flex-direction: row;
  -webkit-box-pack: justify;
      -ms-flex-pack: justify;
          justify-content: space-between;
  position: relative;
  -webkit-box-align: center;
      -ms-flex-align: center;
          align-items: center;
  width: 90%;
}
header .right {
  display: -webkit-box;
  display: -ms-flexbox;
  display: flex;
  gap: 30px;
  -webkit-box-align: center;
      -ms-flex-align: center;
          align-items: center;
}
header .right .links_container {
  display: -webkit-box;
  display: -ms-flexbox;
  display: flex;
}
header .right .links_container ul {
  display: -webkit-box;
  display: -ms-flexbox;
  display: flex;
  list-style: none;
  -webkit-box-orient: horizontal;
  -webkit-box-direction: normal;
      -ms-flex-direction: row;
          flex-direction: row;
  gap: 15px 45px;
}
header .right .links_container ul li {
  position: relative;
}
header .right .links_container ul li a {
  text-decoration: none;
  font-size: 20px;
  color: var(--white-color);
  cursor: pointer;
  font-family: system-ui;
  position: relative;
  font-weight: bold;
}
header .right .links_container ul li.active a:after {
  content: "";
  position: absolute;
  background-color: white;
  height: 12px;
  width: 100%;
  right: 0;
  bottom: -32px;
  border-top-right-radius: 10px;
  border-top-left-radius: 10px;
}
header .right .links_container .burgerIcon {
  display: none;
}
header .right .links_container .burgerIcon span {
  display: block;
  width: 35px;
  height: 5px;
  color: white;
  background-color: white;
  margin: 7px 0;
  border-radius: 2px;
}
header .icons {
  display: -webkit-box;
  display: -ms-flexbox;
  display: flex;
  -webkit-box-orient: horizontal;
  -webkit-box-direction: normal;
      -ms-flex-direction: row;
          flex-direction: row;
  -webkit-column-gap: 35px;
     -moz-column-gap: 35px;
          column-gap: 35px;
  -webkit-box-pack: justify;
      -ms-flex-pack: justify;
          justify-content: space-between;
}
header .icons li {
  position: relative;
  list-style: none;
}
header .icons li span.material-symbols-outlined {
  margin-left: 5px;
  height: 22px;
}
header .icons li a {
  display: -webkit-box;
  display: -ms-flexbox;
  display: flex;
  -webkit-box-align: center;
      -ms-flex-align: center;
          align-items: center;
  text-decoration: none;
  font-size: 20px;
  color: var(--white-color);
  cursor: pointer;
  font-family: system-ui;
  position: relative;
  -webkit-box-orient: horizontal;
  -webkit-box-direction: reverse;
      -ms-flex-direction: row-reverse;
          flex-direction: row-reverse;
}
header .icons li.active a:after {
  content: "";
  position: absolute;
  background-color: white;
  height: 16px;
  width: 100%;
  right: 0;
  bottom: -35px;
  border-top-right-radius: 10px;
  border-top-left-radius: 10px;
}
header .icons .cart {
  position: relative;
}
header .icons .cart li .material-symbols-outlined {
  margin-left: 5px;
  height: 28px;
}
header .icons .cart li .itemsInCart {
  background-color: red;
  font-size: 13px;
  border-radius: 50%;
  height: 20px;
  width: 20px;
  text-align: center;
  position: absolute;
  top: -8px;
  right: -10px;
  display: unset;
}

/*########################################## Header End ##########################################################*/`