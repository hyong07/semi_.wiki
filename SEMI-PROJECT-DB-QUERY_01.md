CREATE TABLE member
(
    id         VARCHAR2(20)     NOT NULL, 
    pw         VARCHAR2(20)     NULL, 
    name       VARCHAR2(20)     NULL, 
    phone      VARCHAR2(20)     NULL, 
    email      VARCHAR2(50)     NULL, 
    address    VARCHAR2(200)    NULL, 
    point      VARCHAR2(10)     NULL, 
    CONSTRAINT MEMBER_PK PRIMARY KEY (id)
);


CREATE TABLE board
(
    board_seq         NUMBER            NOT NULL, 
    seller_id          VARCHAR2(20)      NULL, 
    category           VARCHAR2(30)      NULL, 
    detail_category    VARCHAR2(20)      NULL, 
    title              VARCHAR2(200)     NULL, 
    contents           VARCHAR2(4000)    NULL, 
    address            VARCHAR2(20)      NULL, 
    write_date         DATE              NULL, 
    sell_type          VARCHAR2(3)       NULL, 
    sell_status        VARCHAR2(20)      NULL, 
    end_date           DATE              NULL, 
    CONSTRAINT BOARD_PK PRIMARY KEY (board_seq)
);


ALTER TABLE board
    ADD CONSTRAINT FK_board_seller_id_member_id FOREIGN KEY (seller_id)
        REFERENCES member (id);


create sequence board_sequence
start with 1
increment by 1
nomaxvalue
nocache;




CREATE TABLE files
(
    file_seq              NUMBER           NOT NULL, 
    board_no              number     NULL, 
    original_fule_name    VARCHAR2(255)    NULL, 
    system_file_name      VARCHAR2(255)    NULL, 
    CONSTRAINT FILE_PK PRIMARY KEY (file_seq)
);


ALTER TABLE files
    ADD CONSTRAINT FK_file_board_no_board_board_s FOREIGN KEY (board_no)
        REFERENCES board (board_seq);


create sequence file_seq
start with 1
increment by 1
nomaxvalue
nocache;


CREATE TABLE product
(
    board_no          number    NULL, 
    product_seq        NUMBER          NULL, 
    category           VARCHAR2(20)    NULL, 
    detail_category    VARCHAR2(20)    NULL, 
    sell_price         VArCHAR2(20)    NULL, 
    sell_count         VARCHAR2(20)    NULL   
);


ALTER TABLE product
    ADD CONSTRAINT FK_product_board_no_board_boar FOREIGN KEY (board_no)
        REFERENCES board (board_seq);


create sequence product_seq
start with 1
increment by 1
nomaxvalue
nocache;


CREATE TABLE category
(
    main_category    VARCHAR2(20)    NULL, 
    sub_category     VARCHAR2(20)    NULL   
);
