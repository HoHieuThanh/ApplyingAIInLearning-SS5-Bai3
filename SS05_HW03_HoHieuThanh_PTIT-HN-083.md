###### **1. Phân tích các lỗ hổng nghiêm trọng của mã nguồn ban đầu**



Đoạn mã:



public void transfer(Long fromAccountId, Long toAccountId, double amount) {



&#x20;   Account from = accountRepository.findById(fromAccountId).orElse(null);



&#x20;   Account to = accountRepository.findById(toAccountId).orElse(null);



&#x20;   from.setBalance(from.getBalance() - amount);



&#x20;   to.setBalance(to.getBalance() + amount);



&#x20;   accountRepository.save(from);



&#x20;   accountRepository.save(to);



}



Mặc dù "chạy được", nhưng trong hệ thống ngân hàng thực tế đây là đoạn code có rủi ro rất cao.



1.1. Không kiểm tra null (Null Safety)



Ví dụ:



Account from = accountRepository.findById(fromAccountId).orElse(null);



Nếu tài khoản không tồn tại:



from == null



thì:



from.setBalance(...)



sẽ gây:



NullPointerException



1.2. Không kiểm tra số tiền hợp lệ



Các trường hợp sau đều được phép:



transfer(1L, 2L, -1000);



hoặc



transfer(1L, 2L, 0);



Điều này làm sai nghiệp vụ ngân hàng.



1.3. Không kiểm tra số dư



Ví dụ:



Balance = 1.000.000

Transfer = 5.000.000



Kết quả:



Balance = -4.000.000



Dẫn tới số dư âm.



1.4. Không có Transaction (ACID Violation)



Giả sử:



save(from);



thành công.



Nhưng:



save(to);



bị lỗi database.



Kết quả:



Tài khoản gửi đã bị trừ tiền.

Tài khoản nhận chưa nhận tiền.



=> Mất tiền.



Đây là vi phạm tính:



Atomicity



của ACID.



1.5. Không xử lý Exception



Ví dụ:



DB mất kết nối

Deadlock

Constraint Violation



Tất cả exception đều bị đẩy ra ngoài không kiểm soát.



1.6. Không có Logging



Production cần ghi nhận:



Ai chuyển tiền

Chuyển bao nhiêu

Thành công hay thất bại

Thời điểm xảy ra



Code hiện tại không log gì cả.



1.7. Sử dụng double cho tiền tệ

double amount



là nguy hiểm.



Ví dụ:



0.1 + 0.2 != 0.3



Nên dùng:



BigDecimal



trong hệ thống tài chính.



###### **2. Chuỗi Prompt cải tiến đầu ra**



**Vòng 1:**

Hãy đóng vai trò Senior Java Backend Developer.



Tôi có đoạn code chuyển tiền giữa hai tài khoản ngân hàng như sau:



public void transfer(Long fromAccountId, Long toAccountId, double amount) {



&#x20;   Account from = accountRepository.findById(fromAccountId).orElse(null);



&#x20;   Account to = accountRepository.findById(toAccountId).orElse(null);



&#x20;   from.setBalance(from.getBalance() - amount);



&#x20;   to.setBalance(to.getBalance() + amount);



&#x20;   accountRepository.save(from);



&#x20;   accountRepository.save(to);



}



Hãy cải tiến độ Robustness của code.



Yêu cầu:



Kiểm tra tài khoản nguồn tồn tại.

Kiểm tra tài khoản đích tồn tại.

Kiểm tra amount > 0.

Kiểm tra số dư đủ để chuyển.

Sử dụng BigDecimal thay cho double.

Tạo các Custom Exception:

AccountNotFoundException

InvalidAmountException

InsufficientBalanceException

Không dùng return null.

Giải thích từng thay đổi.



**Vòng 2:**

Tiếp tục cải tiến đoạn code ở vòng trước.



Yêu cầu:



Chuyển sang Spring Boot Service chuẩn.

Thêm @Transactional để đảm bảo Atomicity.

Sử dụng Lombok:

@RequiredArgsConstructor

@Slf4j

Log:

Bắt đầu chuyển tiền

Chuyển thành công

Chuyển thất bại

Nếu exception xảy ra phải rollback transaction.

Áp dụng Clean Code:

Method ngắn gọn

Tên biến rõ nghĩa

Tách validation thành method riêng

Trình bày mã nguồn hoàn chỉnh.



**Vòng 3:**

Tiếp tục cải tiến phiên bản ở vòng trước.



Yêu cầu:



Không trả về void nữa.

Trả về DTO:

public class TransactionResult {

&#x20;   private boolean success;

&#x20;   private String message;

&#x20;   private BigDecimal transferredAmount;

}

Viết JUnit 5 + Mockito Test.



Kịch bản test:



Tài khoản nguồn có 1.000.000 VND

Chuyển 2.000.000 VND

Phải ném InsufficientBalanceException

Kiểm tra:

Exception được throw

Không gọi save()

Transaction thất bại

Trình bày đầy đủ code service, DTO và test case.



###### **3. Mã nguồn tối ưu**

*DTO*

*package com.smartcheck.banking.dto;*



*import lombok.Builder;*

*import lombok.Getter;*



*import java.math.BigDecimal;*



*@Getter*

*@Builder*

*public class TransactionResult {*



&#x20;   *private boolean success;*



&#x20;   *private String message;*



&#x20;   *private BigDecimal transferredAmount;*

*}*

*TransferService*

*package com.smartcheck.banking.service;*



*import com.smartcheck.banking.dto.TransactionResult;*

*import com.smartcheck.banking.entity.Account;*

*import com.smartcheck.banking.exception.AccountNotFoundException;*

*import com.smartcheck.banking.exception.InsufficientBalanceException;*

*import com.smartcheck.banking.exception.InvalidAmountException;*

*import com.smartcheck.banking.repository.AccountRepository;*

*import lombok.RequiredArgsConstructor;*

*import lombok.extern.slf4j.Slf4j;*

*import org.springframework.stereotype.Service;*

*import org.springframework.transaction.annotation.Transactional;*



*import java.math.BigDecimal;*



*@Service*

*@RequiredArgsConstructor*

*@Slf4j*

*public class TransferService {*



&#x20;   *private final AccountRepository accountRepository;*



&#x20;   *@Transactional(rollbackFor = Exception.class)*

&#x20;   *public TransactionResult transfer(*

&#x20;           *Long sourceAccountId,*

&#x20;           *Long destinationAccountId,*

&#x20;           *BigDecimal amount) {*



&#x20;       *log.info(*

&#x20;               *"Start transfer: from={}, to={}, amount={}",*

&#x20;               *sourceAccountId,*

&#x20;               *destinationAccountId,*

&#x20;               *amount*

&#x20;       *);*



&#x20;       *validateAmount(amount);*



&#x20;       *Account sourceAccount =*

&#x20;               *findAccountById(sourceAccountId);*



&#x20;       *Account destinationAccount =*

&#x20;               *findAccountById(destinationAccountId);*



&#x20;       *validateSufficientBalance(*

&#x20;               *sourceAccount,*

&#x20;               *amount*

&#x20;       *);*



&#x20;       *debit(sourceAccount, amount);*



&#x20;       *credit(destinationAccount, amount);*



&#x20;       *accountRepository.save(sourceAccount);*

&#x20;       *accountRepository.save(destinationAccount);*



&#x20;       *log.info(*

&#x20;               *"Transfer success: from={}, to={}, amount={}",*

&#x20;               *sourceAccountId,*

&#x20;               *destinationAccountId,*

&#x20;               *amount*

&#x20;       *);*



&#x20;       *return TransactionResult.builder()*

&#x20;               *.success(true)*

&#x20;               *.message("Transfer completed successfully")*

&#x20;               *.transferredAmount(amount)*

&#x20;               *.build();*

&#x20;   *}*



&#x20;   *private Account findAccountById(Long accountId) {*



&#x20;       *return accountRepository.findById(accountId)*

&#x20;               *.orElseThrow(*

&#x20;                       *() -> new AccountNotFoundException(accountId)*

&#x20;               *);*

&#x20;   *}*



&#x20;   *private void validateAmount(BigDecimal amount) {*



&#x20;       *if (amount == null*

&#x20;               *|| amount.compareTo(BigDecimal.ZERO) <= 0) {*



&#x20;           *throw new InvalidAmountException(*

&#x20;                   *"Amount must be greater than zero"*

&#x20;           *);*

&#x20;       *}*

&#x20;   *}*



&#x20;   *private void validateSufficientBalance(*

&#x20;           *Account sourceAccount,*

&#x20;           *BigDecimal amount) {*



&#x20;       *if (sourceAccount.getBalance()*

&#x20;               *.compareTo(amount) < 0) {*



&#x20;           *throw new InsufficientBalanceException(*

&#x20;                   *sourceAccount.getId()*

&#x20;           *);*

&#x20;       *}*

&#x20;   *}*



&#x20;   *private void debit(*

&#x20;           *Account sourceAccount,*

&#x20;           *BigDecimal amount) {*



&#x20;       *sourceAccount.setBalance(*

&#x20;               *sourceAccount.getBalance()*

&#x20;                       *.subtract(amount)*

&#x20;       *);*

&#x20;   *}*



&#x20;   *private void credit(*

&#x20;           *Account destinationAccount,*

&#x20;           *BigDecimal amount) {*



&#x20;       *destinationAccount.setBalance(*

&#x20;               *destinationAccount.getBalance()*

&#x20;                       *.add(amount)*

&#x20;       *);*

&#x20;   *}*

*}*

*JUnit 5 + Mockito Test*

*Kịch bản*

*Source Account Balance = 1.000.000*

*Transfer Amount = 2.000.000*



*Expected:*



*InsufficientBalanceException*



*và:*



*save() không được gọi*

*package com.smartcheck.banking.service;*



*import com.smartcheck.banking.entity.Account;*

*import com.smartcheck.banking.exception.InsufficientBalanceException;*

*import com.smartcheck.banking.repository.AccountRepository;*

*import org.junit.jupiter.api.Test;*

*import org.junit.jupiter.api.extension.ExtendWith;*

*import org.mockito.InjectMocks;*

*import org.mockito.Mock;*

*import org.mockito.junit.jupiter.MockitoExtension;*



*import java.math.BigDecimal;*

*import java.util.Optional;*



*import static org.junit.jupiter.api.Assertions.assertThrows;*

*import static org.mockito.Mockito.never;*

*import static org.mockito.Mockito.verify;*

*import static org.mockito.Mockito.when;*



*@ExtendWith(MockitoExtension.class)*

*class TransferServiceTest {*



&#x20;   *@Mock*

&#x20;   *private AccountRepository accountRepository;*



&#x20;   *@InjectMocks*

&#x20;   *private TransferService transferService;*



&#x20;   *@Test*

&#x20;   *void shouldThrowExceptionWhenBalanceIsInsufficient() {*



&#x20;       *Long sourceAccountId = 1L;*

&#x20;       *Long destinationAccountId = 2L;*



&#x20;       *Account sourceAccount = new Account();*

&#x20;       *sourceAccount.setId(sourceAccountId);*

&#x20;       *sourceAccount.setBalance(*

&#x20;               *BigDecimal.valueOf(1\_000\_000)*

&#x20;       *);*



&#x20;       *Account destinationAccount = new Account();*

&#x20;       *destinationAccount.setId(destinationAccountId);*

&#x20;       *destinationAccount.setBalance(*

&#x20;               *BigDecimal.valueOf(5\_000\_000)*

&#x20;       *);*



&#x20;       *when(accountRepository.findById(sourceAccountId))*

&#x20;               *.thenReturn(Optional.of(sourceAccount));*



&#x20;       *when(accountRepository.findById(destinationAccountId))*

&#x20;               *.thenReturn(Optional.of(destinationAccount));*



&#x20;       *BigDecimal transferAmount =*

&#x20;               *BigDecimal.valueOf(2\_000\_000);*



&#x20;       *assertThrows(*

&#x20;               *InsufficientBalanceException.class,*

&#x20;               *() -> transferService.transfer(*

&#x20;                       *sourceAccountId,*

&#x20;                       *destinationAccountId,*

&#x20;                       *transferAmount*

&#x20;               *)*

&#x20;       *);*



&#x20;       *verify(accountRepository, never())*

&#x20;               *.save(sourceAccount);*



&#x20;       *verify(accountRepository, never())*

&#x20;               *.save(destinationAccount);*

&#x20;   *}*

*}*

