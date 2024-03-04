# Post -> Create Account

## 1 - Diagrama de sequência
![Sequence](https://github.com/ivanfigueiredo/project-java/blob/assets/assets/sequence/sequence_createAccount.png)

## 2 - Diagram de componentes
![Component](https://github.com/ivanfigueiredo/project-java/blob/assets/assets/component/component_createAccount.png)

## 3 - Diagrama de Classes
![Class](https://github.com/ivanfigueiredo/project-java/blob/assets/assets/class/class_createAccount.jpg)

## 4 - Request Body
<table>
    <caption style="font-weight: bold;">Body</caption>
    <thead>
        <th style="font-weight: bold;">Campo</th>
        <th style="font-weight: bold;">Valor</th>
    </thead>
    <tbody>
        <tr>
            <td>clientId</td>
            <td>String</td>
        </tr>
        <tr>
            <td>agencyNumber</td>
            <td>String</td>
        </tr>
        <tr>
            <td>limit</td>
            <td>int</td>
        </tr>
        <tr>
            <td>balance</td>
            <td>int</td>
        </tr>
        <tr>
            <td>accountType</td>
            <td>int</td>
        </tr>
    </tbody>
</table>

## 5 - Response
<table>
    <caption style="font-weight: bold;">Response</caption>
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

# Patch -> Update Account Limit

## 1 - Diagrama de sequência
![Sequence](https://github.com/ivanfigueiredo/project-java/blob/assets/assets/sequence/sequence_updateAccountLimit.png)

## 2 - Diagram de componentes
![Component](https://github.com/ivanfigueiredo/project-java/blob/assets/assets/component/component_updateAccountLimit.png)

## 3 - Diagrama de Classe
![Class](https://github.com/ivanfigueiredo/project-java/blob/assets/assets/class/class_updateAccountLimit.jpg)

## 4 - Request Body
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
<br />
<table>
    <caption style="font-weight: bold;">Body</caption>
    <thead>
        <th style="font-weight: bold;">Campo</th>
        <th style="font-weight: bold;">Valor</th>
    </thead>
    <tbody>
        <tr>
            <td>amount</td>
            <td>int</td>
        </tr>
    </tbody>
</table>

## 5 - Response
<table>
    <caption style="font-weight: bold;">Response</caption>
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
            <td>limit</td>
            <td>int</td>
        </tr>
    </tbody>
</table>  

# GET -> Account Detail

## 1 - Diagrama de sequência
![Sequence](https://github.com/ivanfigueiredo/project-java/blob/assets/assets/sequence/sequence_getAccount.png)

## 2 - Diagram de componentes
![Component](https://github.com/ivanfigueiredo/project-java/blob/assets/assets/component/component_getAccount.png)

## 3 - Diagrama de Classe
![Class](https://github.com/ivanfigueiredo/project-java/blob/assets/assets/class/class_getAccount.jpg)

## 4 - Request Body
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

## 5 - Response
<table>
    <caption style="font-weight: bold;">Response</caption>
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
            <td>clientId</td>
            <td>String</td>
        </tr>
        <tr>
            <td>agencyNumber</td>
            <td>String</td>
        </tr>
        <tr>
            <td>accountNumber</td>
            <td>String</td>
        </tr>
        <tr>
            <td>balance</td>
            <td>int</td>
        </tr>
        <tr>
            <td>limit</td>
            <td>int</td>
        </tr>
        <tr>
            <td>accountType</td>
            <td>String</td>
        </tr>
        <tr>
            <td>createdAt</td>
            <td>String</td>
        </tr>
    </tbody>
</table>