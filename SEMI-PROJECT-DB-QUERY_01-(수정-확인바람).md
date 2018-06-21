create table member (
id varchar(20) primary key,
pw varchar(20) not null, 
name varchar(20) not null,
phone varchar(20) not null,
email varchar(50) not null,
address varchar(200) not null,
point varchar(10) not null 
);

create table board(
board_seq number primary key, 
seller_id varchar(20) references member(id), 
title varchar(200) not null,
contents varchar(4000) not null, 
write_date date, 
sell_type varchar(3) check(sell_type in('a','s')),
sell_status varchar(5),
end_date date
);


create table product(
board_no number references board(board_seq),
product_seq number not null, 
category varchar(30) not null,
detail_category varchar(30) not null, 
sell_price varchar(20) not null,
sell_count varchar(20) not null 
);

create sequence product_sequence start with 1 increment by 1 nomaxvalue nocache;

create table files(
file_seq number primary key,
board_no number not null references board(board_seq) on delete cascade,
original_file_name varchar(255) not null, 
system_file_name varchar(255) not null 
);

create sequence
file_sequence start with 1
increment by 1
nomaxvalue nocache;


create sequence 
board_seq_sequence start with 1 
increment by 1 
nomaxvalue nocache;

create table category(
main_category varchar(20) not null,
sub_category varchar(20) not null
);