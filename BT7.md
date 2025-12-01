# User Story & Acceptance Criteria (Gherkin) - Thêm sản phẩm vào giỏ hàng

**User Story:**
Là một khách hàng, tôi muốn thêm sản phẩm vào giỏ hàng để có thể mua nhiều món trong cùng một đơn.

## Acceptance Criteria (Gherkin)

### Scenario 1: Thêm sản phẩm vào giỏ hàng
**Given** người dùng đang xem trang sản phẩm hoặc danh sách sản phẩm
**When** người dùng nhấn nút "Thêm vào giỏ hàng" cho một sản phẩm
**Then** sản phẩm đó được thêm vào giỏ hàng và hiển thị trong danh sách giỏ hàng

### Scenario 2: Hiển thị thông tin sản phẩm trong giỏ hàng
**Given** giỏ hàng đã có ít nhất một sản phẩm
**When** người dùng mở giỏ hàng
**Then** giỏ hàng hiển thị đầy đủ thông tin các sản phẩm đã thêm (tên, số lượng, giá, tổng tiền)

### Scenario 3: Cập nhật số lượng sản phẩm khi thêm nhiều lần
**Given** người dùng đã thêm một sản phẩm vào giỏ hàng
**When** người dùng tiếp tục thêm cùng sản phẩm đó vào giỏ hàng
**Then** số lượng sản phẩm trong giỏ hàng được tăng lên tương ứng và tổng tiền được cập nhật
