# NFT-clan-system-grouping-NFTs-by-clan-id-
NFT “clan” system (grouping NFTs by clan id)
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC721/ERC721.sol";

contract ClanNFT is ERC721 {
    uint256 public nextId;
    mapping(uint256 => uint256) public clanOf;

    constructor() ERC721("ClanNFT", "CLN") {}

    function mint(uint256 clanId) public {
        uint256 id = nextId++;
        _mint(msg.sender, id);
        clanOf[id] = clanId;
    }
}
