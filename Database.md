
CREATE database shoppingmall; <br>
grant all privileges on shoppingmall.* to shopping@'%' identified by '1234'; <br> 
grant all privileges on jspbeginner.* to shopping@'localhost' identified by '1234'; <br>
flush privileges; <br>
mysql -u shopping -p <br>
1234 <br>
use shoppingmall <br>

***

create table member( <br>
 num int primary key AUTO_INCREMENT, <br>
 id varchar(20) unique not null, <br>
 password varchar(20) not null, <br>
 name varchar(15) not null, <br>
 birth_date date not null, <br>
 gender varchar(5) not null, <br>
 email varchar(40) not null, <br>
 reg_date datetime not null, <br>
 address_main varchar(30) not null, <br>
 address_detail varchar(60) not null, <br>
 tel varchar(20) not null, <br>
 phone_tel varchar(20) not null, <br>
 grade int not null, <br>
 totalprice int not null, <br>
 point int not null <br>
); <br>


***

create table product( <br>
 product_num int primary key AUTO_INCREMENT, <br>
 product_name varchar(70) not null, <br>
 product_price int not null, <br>
 product_contents varchar(300), <br>
 category_main int not null, <br>
 category_sub int not null, <br>
 price_count int not null, <br>
 img_main varchar(80) not null, <br>
 img_contents varchar(80) not null, <br>
 brand varchar(80), <br>
 discount int); <br>

***

create table reviewboard( <br>
 review_num int primary key AUTO_INCREMENT, <br>
 id varchar(20) not null, <br>
 subject varchar(70) not null, <br>
 content varchar(400) not null, <br>
 img varchar(50), <br>
 readcount int not null, <br>
 date datetime not null, <br>
 like_count int not null, <br>
 star int, <br>
 product_num int, <br>
 constraint board_pnum_FK_NN FOREIGN KEY(product_num) REFERENCES product(product_num) on delete cascade on update cascade <br>
); <br>

***

create table review_like( <br>
 review_num int, <br>
 id varchar(20), <br>
 constraint like_renum_FK_NN FOREIGN KEY(review_num) REFERENCES reviewboard(review_num) on delete cascade on update cascade, <br>
 constraint like_mid_FK_NN FOREIGN KEY(id) REFERENCES member(id) on delete cascade on update cascade <br>
); <br>

***

create table qna( <br>
 qna_num int primary key AUTO_INCREMENT, <br>
 product_num int, <br>
 re_ref int, <br>
 re_lev int, <br>
 buynum int, <br>
 constraint qna_pnum_FK_NN FOREIGN KEY(product_num) REFERENCES product(product_num) on delete cascade on update cascade <br>
); <br>
 
***

create table cart( <br>
product_num int, <br>
id varchar(20), <br>
product_count int, <br>
constraint cart_pnum_FK_NN FOREIGN KEY(product_num) REFERENCES product(product_num) on delete cascade on update cascade, <br>
constraint cart_mid_FK_NN FOREIGN KEY(id) REFERENCES member(id) on delete cascade on update cascade <br>
); <br>

***

create table buylist( <br>
buynum int, <br>
id varchar(20), <br>
product_num int, <br>
product_count int, <br>
delivery_name varchar(15), <br>
delivery_mtel varchar(20), <br>
delivery_address varchar(150), <br>
constraint buylist_pnum_FK_NN FOREIGN KEY(product_num) REFERENCES product(product_num) on delete cascade on update cascade, <br>
constraint buylist_mid_FK_NN FOREIGN KEY(id) REFERENCES member(id) on delete cascade on update cascade <br>
); <br>

***

create table user_coupon( <br>
coupon_num int primary key AUTO_INCREMENT, <br>
id varchar(20), <br>
start_date datetime, <br>
last_date datetime, <br>
usecheck int, <br>
constraint coupon_mid_FK_NN FOREIGN KEY(id) REFERENCES member(id) on delete cascade on update cascade <br>
); <br>

***

create table coupon( <br>
coupon_num int primary key AUTO_INCREMENT, <br>
coupon_name varchar(80), <br>
coupon_percent int not null, <br>
coupon_limit int, <br>
coupon_limitmax int, <br>
category int <br>
); <br>