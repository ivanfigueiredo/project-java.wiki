# Post -> Deposit

## 1. Diagrama de sequência
![Component](https://github.com/ivanfigueiredo/project-java/blob/assets/assets/sequence/sequence_transactionDeposit.png)

## 2. Diagrama de componentes
![Component](https://github.com/ivanfigueiredo/project-java/blob/assets/assets/component/component_transactionDeposit.png)

## 3. Diagrama de Classes
![Class](https://github.com/ivanfigueiredo/project-java/blob/assets/assets/class/class_transactionDeposit.jpg)

## 4. Request Body
<table>
    <caption style="font-weight: bold;">Body</caption>
    <thead>
        <th style="font-weight: bold;">Campo</th>
        <th style="font-weight: bold;">Valor</th>
    </thead>
    <tbody>
        <tr>
            <td>accountIdFrom</td>
            <td>String</td>
        </tr>
        <tr>
            <td>amount</td>
            <td>int</td>
        </tr>
    </tbody>
</table>

## 5. Response
No Content


# Post -> Withdraw

## 1. Diagrama de sequência
![Component](https://github.com/ivanfigueiredo/project-java/blob/assets/assets/sequence/sequence_transactionWithdraw.png)

## 2. Diagrama de componentes
![Component](https://github.com/ivanfigueiredo/project-java/blob/assets/assets/component/component_transactionWithdraw.png)

## 3. Diagrama de Classes
![Class](https://github.com/ivanfigueiredo/project-java/blob/assets/assets/class/class_transactionWithdraw.jpg)

## 4. Request Body
<table>
    <caption style="font-weight: bold;">Body</caption>
    <thead>
        <th style="font-weight: bold;">Campo</th>
        <th style="font-weight: bold;">Valor</th>
    </thead>
    <tbody>
        <tr>
            <td>accountId</td>
            <td>String</td>
        </tr>
        <tr>
            <td>amount</td>
            <td>int</td>
        </tr>
    </tbody>
</table>

## 5. Response
No Content


# Post -> Transfer

## 1. Diagrama de sequência
![Component](https://github.com/ivanfigueiredo/project-java/blob/assets/assets/sequence/sequence_transactionTransfer.png)

## 2. Diagrama de componentes
![Component](https://github.com/ivanfigueiredo/project-java/blob/assets/assets/component/component_transactionTransfer.png)

## 3. Diagrama de Classes
![Class](https://github.com/ivanfigueiredo/project-java/blob/assets/assets/class/class_transactionTransfer.jpg)

## 4. Request Body
<table>
    <caption style="font-weight: bold;">Body</caption>
    <thead>
        <th style="font-weight: bold;">Campo</th>
        <th style="font-weight: bold;">Valor</th>
    </thead>
    <tbody>
        <tr>
            <td>accountIdFrom</td>
            <td>String</td>
        </tr>
        <tr>
            <td>accountIdTo</td>
            <td>String</td>
        </tr>
        <tr>
            <td>amount</td>
            <td>int</td>
        </tr>
    </tbody>
</table>

## 5. Response
No Content


# GET -> Export transactions CSV

## 1. Diagrama de sequência
![Component](https://github.com/ivanfigueiredo/project-java/blob/assets/assets/sequence/sequence_exportTransactionToCSV.png)

## 2. Diagrama de componentes
![Component](https://github.com/ivanfigueiredo/project-java/blob/assets/assets/component/component_exportTransactionToCSV.png)

## 3. Diagrama de Classes
![Class](https://github.com/ivanfigueiredo/project-java/blob/assets/assets/class/class_exportTransactionToCSV.jpg)
<bf />
## 4. Request Body
<table>
    <caption style="font-weight: bold;">Params</caption>
    <thead>
        <th style="font-weight: bold;">Campo</th>
        <th style="font-weight: bold;">Valor</th>
    </thead>
    <tbody>
        <tr>
            <td>accountId</td>
            <td>String</td>
        </tr>
    </tbody>
</table>

## 5. Response

# GET -> Get Transactions List

## 1. Diagrama de sequência
![Component](https://github.com/ivanfigueiredo/project-java/blob/assets/assets/sequence/sequence_getTransactionList.png)

## 2. Diagrama de componentes
![Component](https://github.com/ivanfigueiredo/project-java/blob/assets/assets/component/component_getTransactionList.png)

## 3. Diagrama de Classes
![Class](https://github.com/ivanfigueiredo/project-java/blob/assets/assets/class/class_getTransactionList.jpg)

## 4. Request Body
<table>
    <caption style="font-weight: bold;">Params</caption>
    <thead>
        <th style="font-weight: bold;">Campo</th>
        <th style="font-weight: bold;">Valor</th>
    </thead>
    <tbody>
        <tr>
            <td>accountId</td>
            <td>String</td>
        </tr>
    </tbody>
</table>

## 5. Response
<table>
    <caption style="font-weight: bold;">Response</caption>
    <thead>
        <th style="font-weight: bold;">Campo</th>
        <th style="font-weight: bold;">Valor</th>
    </thead>
    <tbody>
        <tr>
            <td>[].accountId</td>
            <td>String</td>
        </tr>
        <tr>
            <td>[].clientId</td>
            <td>String</td>
        </tr>
        <tr>
            <td>[].owner</td>
            <td>String</td>
        </tr>
        <tr>
            <td>[].transactionId</td>
            <td>String</td>
        </tr>
        <tr>
            <td>[].balance</td>
            <td>int</td>
        </tr>
        <tr>
            <td>[].amount</td>
            <td>int</td>
        </tr>
        <tr>
            <td>[].transactionType</td>
            <td>String</td>
        </tr>
        <tr>
            <td>[].createdAt</td>
            <td>String</td>
        </tr>
        <tr>
            <td>[].accountIdTarget</td>
            <td>String | null</td>
        </tr>
    </tbody>
</table>