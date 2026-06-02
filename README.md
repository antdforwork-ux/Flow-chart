# Flow-chart
graph TD
    Start([Bắt đầu]) --> B1[Tiếp nhận yêu cầu của Chủ đầu tư<br>hoặc dựa theo bản vẽ hiện tại]
    B1 --> B2[Thiết kế bản vẽ<br>Mặt bằng & Chi tiết lắp đặt]
    B2 --> B3[Bóc tách khối lượng]
    B3 --> B4[Trao đổi với anh Tần<br>về khối lượng]
    B4 --> B5[Đệ trình bản vẽ cho<br>Tư vấn thiết kế]
    
    B5 --> D1{TVTK<br>chấp nhận?}
    D1 -- Không --> B2
    D1 -- Có --> B6[Đệ trình trực tiếp cho<br>Chủ đầu tư]
    
    B6 --> D2{CĐT<br>chấp nhận?}
    D2 -- Không --> B2
    D2 -- Có --> B7[Tiến hành đặt hàng &<br>Lên kế hoạch thi công]
    
    B7 --> B8[Nghiệm thu hàng hóa<br>Chuẩn bị tài liệu ➔ Mời TVGS ➔ Lưu trữ]
    B8 --> B9[Nghiệm thu lắp đặt<br>Chuẩn bị tài liệu ➔ Mời TVGS ➔ Lưu trữ]
    B9 --> End([Kết thúc])
    
    classDef process fill:#f9f9f9,stroke:#333,stroke-width:2px;
    classDef decision fill:#e1f5fe,stroke:#03a9f4,stroke-width:2px;
    class B1,B2,B3,B4,B5,B6,B7,B8,B9 process;
    class D1,D2 decision;
