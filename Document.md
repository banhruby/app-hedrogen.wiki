# Hydrogen overview
Hydrogen là một framework web front-end được sử dụng để xây dựng các page mua hàng của Shopify. Nó bao gồm cấu trúc, thành phần để dev có thể dùng để tạo 1 page mua hàng cho người dùng.
# Vite
Vite là một công cụ xây dựng nhằm mục đích cung cấp trải nghiệm phát triển nhanh hơn và gọn gàng hơn cho các dự án web hiện đại.

Vite cải thiện thời gian bắt đầu của dev server bằng cách chia các modules trong ứng dụng thành hai loại: dependencies and source code.

Dependencies: Các phần phụ thuộc chủ yếu là JavaScript đơn giản không thay đổi thường xuyên trong quá trình phát triển. VD các thư viện của Javascript. Vite pre-bundle các thư viện Javascript bằng ES-build được viết bằng Go, có tốc độ nhanh hơn 10 - 100 lần so với JavaScript-based bundlers.
Source code: Mã nguồn thường chứa JavaScript không thuần túy cần chuyển đổi (VD: các thành phần JSX, CSS hoặc Vue / Svelte). Và các file source code sẽ không tải lên cùng 1 lúc, mà nó sẽ dựa vào router để load các file phụ thuộc. Vì vậy mà để chạy được Vite thì cần browser support
# How Hydrogen work

Hydrogen hoạt động theo nguyên lý Server Side Render(SSR)

Nó bao gồm một plugin Vite cung (SSR) và hydration middleware

Hydrogen chứa các  components, hooks, and utilities mà bạn có thể sử dụng để xây dựng website, cho phép bạn dành nhiều thời gian hơn để xây dựng trải nghiệm độc đáo.

![hydrogen constructure](https://shopify.dev/assets/custom-storefronts/hydrogen/hydrogen-overview-77f639ec52b96e4484140b2c75c238f09035290ffb8220b785695b2085475376.png)