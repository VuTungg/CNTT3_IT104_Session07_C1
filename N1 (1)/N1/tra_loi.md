| Đo                                                                                             | Trước khi sửa         | Sau khi sửa                      |
| ---------------------------------------------------------------------------------------------- | --------------------- | -------------------------------- |
| Bề rộng main                                                                                   | 960 px                | 351 px                           |
| Bề rộng khung đặt lịch tính đến viền                                                           | 1012 px               | 351 px                           |
| Mép phải khung đặt lịch (lề trái của nó cộng bề rộng tính đến viền) so với mép màn hình 390 px | 1012 px (tràn 622 px) | 370.5 px (trong mép 390 px)      |
| Có phải kéo ngang mới đọc hết trang                                                            | Có                    | Không                            |
| font-size của h1 ở cỡ Trung bình / cỡ Lớn                                                      | 30 px / 30 px         | 30 px / lớn hơn theo cài đặt gốc |

1. **Vì sao khung đặt lịch rộng 100% mà vẫn tràn?**
   Ở mô hình mặc định content-box, width: 100% chỉ áp cho vùng nội dung bên trong, sau đó trình duyệt cộng thêm padding (24 px × 2 = 48 px) và border (2 px × 2 = 4 px). Khi main cố định 960 px, .booking-box rộng tới 1012 px nên tràn khỏi cả main lẫn màn hình 390 px. Khi thêm box-sizing: border-box và đặt main { width: 90%; }, tổng bề rộng tính đến viền của khung đặt lịch được giữ gọn trong 351 px.

2. **Vì sao đệm, viền giữ px vẫn ổn khi chữ lớn theo cài đặt?**
   rem ăn theo cỡ chữ gốc của trình duyệt nên chữ vẫn phóng to đúng theo cài đặt Cỡ chữ: Lớn của người dùng. Trong khi đó, padding và border giữ px giúp khung, bảng và lề ổn định, không bị phình mất kiểm soát gây vỡ bố cục hay cuộn ngang
