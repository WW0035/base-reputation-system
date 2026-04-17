// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "https://cdn.jsdelivr.net/npm/@openzeppelin/contracts@4.9.5/access/Ownable.sol";

contract BaseReputation is Ownable {

    struct Vouch {
        address from;
        uint256 timestamp;
    }

    // Bir adresin aldığı vouchlar
    mapping(address => Vouch[]) public receivedVouches;

    // Birinin birine tekrar vouch atmasını engelle
    mapping(address => mapping(address => bool)) public hasVouched;

    // Günlük limit (spam önlemek için)
    mapping(address => uint256) public lastVouchTime;

    uint256 public cooldown = 1 days;

    event Vouched(address indexed from, address indexed to);

    // 👍 Vouch ver
    function vouch(address to) external {
        require(to != msg.sender, "Kendine vouch atamazsin");
        require(!hasVouched[msg.sender][to], "Zaten vouchladin");
        require(block.timestamp >= lastVouchTime[msg.sender] + cooldown, "Cooldown");

        hasVouched[msg.sender][to] = true;
        lastVouchTime[msg.sender] = block.timestamp;

        receivedVouches[to].push(Vouch({
            from: msg.sender,
            timestamp: block.timestamp
        }));

        emit Vouched(msg.sender, to);
    }

    // 📊 Score hesapla
    function getReputation(address user) public view returns (uint256) {
        return receivedVouches[user].length;
    }

    // ⚙️ Ayar
    function setCooldown(uint256 _time) external onlyOwner {
        cooldown = _time;
    }

    // 👀 Vouchları getir
    function getVouches(address user) external view returns (Vouch[] memory) {
        return receivedVouches[user];
    }
}
