# Post -> Create Client

## 1. Diagrama de sequência
![Class](https://github.com/ivanfigueiredo/project-java/blob/assets/assets/sequence/sequence_createClient.png)

## 2. Diagrama de componentes
![Class](https://github.com/ivanfigueiredo/project-java/blob/assets/assets/component/component_createClient.png)

## 3. Diagrama de Classes
![Class](https://github.com/ivanfigueiredo/project-java/blob/assets/assets/class/class_createClient.jpg)

## 4. Request Body
<table>
    <caption style="font-weight: bold;">Body</caption>
    <thead>
        <th style="font-weight: bold;">Campo</th>
        <th style="font-weight: bold;">Valor</th>
    </thead>
    <tbody>
        <tr>
            <td>name</td>
            <td>String</td>
        </tr>
        <tr>
            <td>email</td>
            <td>String</td>
        </tr>
        <tr>
            <td>cpf</td>
            <td>String</td>
        </tr>
        <tr>
            <td>birthDate</td>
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
            <td>clientId</td>
            <td>String</td>
        </tr>
    </tbody>
</table>


# GET -> Client Detail


## 1. Diagrama de sequência
![Component](https://github.com/ivanfigueiredo/project-java/blob/assets/assets/sequence/sequence_getClient.png)

## 2. Diagrama de componentes
![Component](https://github.com/ivanfigueiredo/project-java/blob/assets/assets/component/component_getClient.png)

## 3. Diagrama de Classes
![Class](https://github.com/ivanfigueiredo/project-java/blob/assets/assets/class/class_getClient.jpg)

## 4. Request Body
<table>
    <caption style="font-weight: bold;">Params</caption>
    <thead>
        <th style="font-weight: bold;">Campo</th>
        <th style="font-weight: bold;">Valor</th>
    </thead>
    <tbody>
        <tr>
            <td>clientId</td>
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
            <td>clientId</td>
            <td>String</td>
        </tr>
        <tr>
            <td>name</td>
            <td>String</td>
        </tr>
        <tr>
            <td>email</td>
            <td>String</td>
        </tr>
        <tr>
            <td>cpf</td>
            <td>String</td>
        </tr>
        <tr>
            <td>birthDate</td>
            <td>String</td>
        </tr>
        <tr>
            <td>createdAt</td>
            <td>Strinf</td>
        </tr>
        <tr>
            <td>updatedAt</td>
            <td>String</td>
        </tr>
    </tbody>
</table>


# GET -> Account List


## 1. Diagrama de sequência
![Component](https://github.com/ivanfigueiredo/project-java/blob/assets/assets/sequence/sequence_listAccounts.png)

## 2. Diagrama de componentes
![Component](https://github.com/ivanfigueiredo/project-java/blob/assets/assets/component/component_listAccounts.png)

## 3. Diagrama de Classes
![Class](https://github.com/ivanfigueiredo/project-java/blob/assets/assets/class/class_getAccountList.jpg)

## 4. Request Body
<table>
    <caption style="font-weight: bold;">Params</caption>
    <thead>
        <th style="font-weight: bold;">Campo</th>
        <th style="font-weight: bold;">Valor</th>
    </thead>
    <tbody>
        <tr>
            <td>clientId</td>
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
            <td>[].agencyNumber</td>
            <td>String</td>
        </tr>
        <tr>
            <td>[].accountNumber</td>
            <td>String</td>
        </tr>
        <tr>
            <td>[].balance</td>
            <td>int</td>
        </tr>
        <tr>
            <td>[].limit</td>
            <td>int</td>
        </tr>
        <tr>
            <td>[].accountType</td>
            <td>String</td>
        </tr>
        <tr>
            <td>createdAt</td>
            <td>String</td>
        </tr>
    </tbody>
</table>